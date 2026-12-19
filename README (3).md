# integrationEAI — Réservation d'activités

Application d'intégration **MuleSoft (Mule 4 / Anypoint Studio)** qui orchestre la réservation d'activités : vérification de disponibilité, paiement **Stripe**, création d'un événement **Google Calendar**, et envoi d'un e-mail de confirmation **Gmail** de façon asynchrone.

| | |
|---|---|
| **Artifact** | `com.mycompany:reservatioonactivities:1.0.0-SNAPSHOT` |
| **Runtime Mule** | 4.12.x (`minMuleVersion` 4.12.0) |
| **Java** | 17 |
| **Packaging** | `mule-application` |
| **Plugin Maven** | `mule-maven-plugin` 4.10.1 |

---

## Fonctionnalités

- API REST de réservation (`POST /reservations`) et de consultation (`GET /reservations`)
- Validation du payload et contrôle de disponibilité (places restantes)
- Détection de doublon (même nom de client avec une réservation active)
- Paiement synchrone via l'API Stripe (`/v1/payment_intents`)
- **Scatter-Gather** : agrégation en parallèle des détails BDD, du paiement Stripe et de l'événement Google Calendar
- Routage du message selon le type d'activité (`STANDARD` / `VIP`)
- Notifications asynchrones via **VM Queues** (`confirmation-queue`, `echec-queue`)
- Traçabilité des étapes dans la table `logs_flux` (modes `SYNCHRONE` / `ASYNCHRONE`)
- Compensation en cas d'échec de paiement : place libérée, réservation `ANNULEE`

## Architecture

```mermaid
flowchart TD
    C[Client] -->|POST /reservations| M[main-reservation-flow]
    M --> V{Validation + disponibilité + doublon}
    V -->|400 / 409| E[Réponse d'erreur]
    V -->|OK| DB1[(MySQL: place -1, réservation EN_ATTENTE)]
    DB1 --> S[stripe-payment-subflow]
    S -->|succès| OK[payment-succeeded-subflow]
    S -->|échec| KO[payment-failed-subflow]
    OK --> SG{{Scatter-Gather}}
    SG --> R1[MySQL: détails]
    SG --> R2[Stripe: détails]
    SG --> R3[Google Calendar: événement]
    SG --> CH{type_route}
    CH -->|VIP| T1[Modèle e-mail VIP]
    CH -->|STANDARD| T2[Modèle e-mail standard]
    T1 --> Q1[[VM confirmation-queue]]
    T2 --> Q1
    Q1 --> A1[async-confirmation-vm-flow → Gmail SMTP]
    KO -->|place libérée, ANNULEE| Q2[[VM echec-queue]]
    Q2 --> A2[async-echec-consumer-flow → Gmail SMTP]
```

### Flux Mule

| Flux | Rôle |
|---|---|
| `get-reservations-flow` | `GET /reservations` — liste des réservations (plus récentes en premier) |
| `main-reservation-flow` | `POST /reservations` — validation, disponibilité, doublon, création `EN_ATTENTE` |
| `stripe-payment-subflow` | Création et confirmation du PaymentIntent Stripe |
| `payment-succeeded-subflow` | Statut `PAYEE`, Scatter-Gather, choix du modèle, publication VM |
| `payment-failed-subflow` | Libération de la place, statut `ANNULEE`, publication VM, réponse 402 |
| `async-confirmation-vm-flow` | Consumer VM : e-mail de confirmation + log |
| `async-echec-consumer-flow` | Consumer VM : e-mail d'échec + log |

## Prérequis

- Anypoint Studio 7.x (ou Maven + Mule runtime 4.12.x)
- JDK 17
- Maven 3.8+
- MySQL 8 (base `reservation_eai`)
- Compte **Stripe** en mode test (clé secrète `sk_test_...`)
- Accès **Google Calendar API** (token OAuth 2.0)
- Compte Gmail avec **mot de passe d'application**
- Accès au dépôt Maven Anypoint Exchange (credentials dans `~/.m2/settings.xml`)

## Installation

```bash
git clone <url-du-depot>
cd reservatioonactivities

# Créer la configuration locale à partir du modèle
cp application.properties.example src/main/resources/application.properties
# puis éditer les valeurs (DB, Stripe, Google, Gmail)
```

### Configuration (`application.properties`)

| Propriété | Description |
|---|---|
| `http.port` | Port du listener HTTP (défaut `8087`) |
| `db.host` / `db.port` / `db.user` / `db.password` / `db.database` | Connexion MySQL |
| `stripe.host` / `stripe.secret.key` | API Stripe (mode test) |
| `gcal.host` / `gcal.calendar.id` / `gcal.access.token` | API Google Calendar |
| `gmail.host` / `gmail.port` / `gmail.user` / `gmail.app.password` | SMTP Gmail (STARTTLS) |

> ⚠️ `application.properties` contient des secrets : il est dans `.gitignore`. Ne versionnez que `application.properties.example`.

### Base de données

Tables attendues (schéma `reservation_eai`) :

- `activites` — `id_activite`, `titre`, `date_heure`, `prix`, `places_restantes`, `type_route` (`STANDARD` | `VIP`)
- `reservations` — `id_reservation`, `id_activite`, `client_nom`, `client_email`, `statut` (`EN_ATTENTE` | `PAYEE` | `ANNULEE`), `stripe_payment_id`
- `logs_flux` — `id_reservation`, `etape`, `mode_com` (`SYNCHRONE` | `ASYNCHRONE`), `message`

## Lancer l'application

**Depuis Anypoint Studio** : clic droit sur le projet → *Run As → Mule Application*.

**Depuis Maven (build du package)** :

```bash
mvn clean package
# Livrable : target/reservatioonactivities-1.0.0-SNAPSHOT-mule-application.jar
```

L'API écoute sur `http://localhost:8087`.

## API

### `GET /reservations`

Retourne la liste JSON des réservations.

### `POST /reservations`

```json
{
  "id_activite": 1,
  "client_nom": "Imen Ben Ali",
  "client_email": "client@example.com",
  "payment_method": "pm_card_visa"
}
```

`id_activite`, `client_nom` et `client_email` sont obligatoires. `payment_method` est optionnel (défaut `pm_card_visa`, carte de test Stripe).

| Code | `statut` | Cas |
|---|---|---|
| 200 | `PAYEE` | Paiement réussi, événement Calendar créé, e-mail en file d'attente |
| 400 | `ERREUR_VALIDATION` | Champs obligatoires manquants |
| 402 | `ANNULEE` | Paiement refusé ou annulé (place libérée) |
| 409 | `COMPLET` | Activité introuvable ou plus de places |
| 409 | `DOUBLON_RESERVATION` | Nom de client déjà présent dans une réservation active |

Exemple :

```bash
curl -X POST http://localhost:8087/reservations \
  -H "Content-Type: application/json" \
  -d '{"id_activite":1,"client_nom":"Imen Ben Ali","client_email":"client@example.com"}'
```

## Structure du projet

```
reservatioonactivities/
├── src/main/mule/reservatioonactivities.xml   # Flux Mule
├── src/main/resources/
│   ├── application.properties                 # Config locale (ignorée par Git)
│   ├── log4j2.xml
│   └── api/                                   # Spécifications API (RAML/OAS)
├── src/test/munit/                            # Tests MUnit
├── src/test/resources/log4j2-test.xml
├── exchange-docs/home.md                      # Page Exchange
├── mule-artifact.json
└── pom.xml
```

## Technologies

Mule 4 · DataWeave 2.0 · HTTP / Database / VM / Email (SMTP) connectors · MySQL · Stripe API · Google Calendar API

## Déploiement sur Anypoint Platform

- **CloudHub 2.0 / Runtime Fabric** : injecter les secrets via les *properties* sécurisées de l'environnement plutôt que dans le fichier.
- **Exchange** : documentation éditable dans `exchange-docs/home.md`.

## Auteur

Projet réalisé dans le cadre d'un projet d'intégration EAI.
