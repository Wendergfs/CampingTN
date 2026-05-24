# CampingTN

<p align="center">
  <strong>Plateforme intelligente de camping en Tunisie</strong><br>
  Explorer des centres de camping, reserver un sejour, estimer un budget et gerer une boutique d'equipements.
</p>

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-17-orange">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-3.2-brightgreen">
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-7.0-green">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11-blue">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-Compose-blue">
</p>

---

## Sommaire

- [Apercu](#apercu)
- [Fonctionnalites](#fonctionnalites)
- [Architecture](#architecture)
- [Technologies](#technologies)
- [Installation](#installation)
- [Configuration](#configuration)
- [Comptes de test](#comptes-de-test)
- [API REST](#api-rest)
- [Structure du projet](#structure-du-projet)
- [Modeles IA](#modeles-ia)
- [Workflow Git](#workflow-git)

## Apercu

CampingTN est une application web qui centralise les services utiles aux amateurs de camping en Tunisie :

| Objectif | Description |
| --- | --- |
| Decouverte | Consulter des centres de camping tunisiens par region, gouvernorat et type de site. |
| Reservation | Creer et suivre des reservations avec un compte utilisateur. |
| Budget IA | Estimer le cout d'un sejour selon la destination, la saison, la duree et le nombre de personnes. |
| Boutique | Acheter ou louer des equipements recommandes selon le type de camping. |
| Administration | Gerer utilisateurs, centres, commandes, reservations et taches de maintenance. |

## Fonctionnalites

### Espace visiteur et utilisateur

- Creation de compte, connexion JWT et gestion du profil.
- Exploration des centres de camping disponibles.
- Consultation des details, avis, capacites et informations regionales.
- Prediction de budget avec liste d'equipements essentiels et conseils meteo.
- Creation de reservations et suivi des commandes personnelles.

### Boutique

- Catalogue de produits de camping.
- Filtres par categorie.
- Recommandations d'equipements selon le type de site.
- Support achat et location.
- Gestion des commandes authentifiees.

### Administration

- Tableau de bord global.
- Gestion complete des utilisateurs.
- Creation, modification et suppression des centres de camping.
- Gestion des produits, commandes, reservations et maintenances.
- Acces protege par role `ADMIN`.

## Architecture

```text
Navigateur
    |
    | Pages Thymeleaf + HTML/CSS/JavaScript
    v
Spring Boot 3.2
    |
    | REST API / JWT / Services metier
    v
MongoDB

Spring Boot
    |
    | HTTP REST
    v
Flask ML API
    |
    | Fallback regles metier + modeles scikit-learn si disponibles
    v
Budget, equipements, risques meteo, recommandations
```

## Technologies

| Couche | Stack |
| --- | --- |
| Backend | Java 17, Spring Boot 3.2, Spring Web |
| Securite | Spring Security, JWT |
| Base de donnees | MongoDB, Spring Data MongoDB |
| Frontend | Thymeleaf, HTML5, CSS3, JavaScript |
| IA / ML | Python, Flask, pandas, numpy, scikit-learn, joblib |
| Build | Maven |
| DevOps | Docker, Docker Compose |

## Installation

### Prerequis

- Java 17+
- Maven 3.9+
- Docker et Docker Compose
- Python 3.11+ si lancement manuel de l'API ML
- Git

### Option 1 - Docker Compose

```bash
git clone https://github.com/Wendergfs/CampingTN.git
cd CampingTN/camping-tunisia
docker compose up --build
```

Services exposes :

| Service | URL |
| --- | --- |
| Application web | `http://localhost:8080` |
| API ML | `http://localhost:5000/health` |
| Mongo Express | `http://localhost:8081` |

### Option 2 - Lancement manuel

Depuis le dossier du module :

```bash
cd camping-tunisia
```

Lancer MongoDB selon la configuration locale :

```bash
mongod --dbpath ./data --port 27018
```

Lancer l'API ML :

```bash
cd ml-notebooks/ml-api
pip install -r requirements.txt
python app.py
```

Lancer Spring Boot :

```bash
cd ../..
mvn clean spring-boot:run
```

Application disponible sur :

```text
http://localhost:8080
```

## Configuration

Les principales valeurs se trouvent dans :

```text
camping-tunisia/src/main/resources/application.properties
```

| Cle | Role |
| --- | --- |
| `server.port` | Port de l'application Spring Boot. |
| `spring.data.mongodb.uri` | URI de connexion MongoDB. |
| `spring.data.mongodb.database` | Nom de la base de donnees. |
| `jwt.secret` | Cle de signature JWT. |
| `jwt.expiration` | Duree de validite du token. |
| `ml.api.url` | URL de l'API Flask ML. |
| `app.admin-signup-code` | Code autorisant la creation d'un administrateur. |

## Comptes de test

Un compte administrateur est cree automatiquement au demarrage si la base est vide :

| Role | Email | Mot de passe |
| --- | --- | --- |
| Admin | `admin@camping.tn` | `Admin@2024` |

Les utilisateurs standards peuvent etre crees depuis l'interface ou via l'API d'inscription.

## API REST

### Authentification

| Methode | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Creer un compte. |
| `POST` | `/api/auth/login` | Se connecter et recevoir un JWT. |
| `GET` | `/api/auth/me` | Recuperer le profil connecte. |
| `PUT` | `/api/auth/me` | Modifier le profil connecte. |

### Camping

| Methode | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/camping-centers` | Lister les centres. |
| `GET` | `/api/camping-centers/{id}` | Consulter un centre. |
| `GET` | `/api/camping-centers/governorate/{gov}` | Filtrer par gouvernorat. |
| `GET` | `/api/camping-centers/type/{siteType}` | Filtrer par type de site. |
| `GET` | `/api/camping-centers/stats` | Obtenir les statistiques regionales. |
| `POST` | `/api/camping-centers/{id}/reviews` | Ajouter un avis. |

### Budget IA

| Methode | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/budget/predict` | Predire le budget d'un sejour. |

Exemple de body :

```json
{
  "governorate": "Kebili",
  "siteType": "DESERT",
  "numberOfPersons": 4,
  "numberOfDays": 3,
  "startDate": "2026-06-15",
  "accommodationType": "TENT"
}
```

### Boutique et commandes

| Methode | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/products` | Lister les produits. |
| `GET` | `/api/products/{id}` | Consulter un produit. |
| `GET` | `/api/products/category/{category}` | Filtrer par categorie. |
| `GET` | `/api/products/recommended/{siteType}` | Voir les recommandations. |
| `POST` | `/api/orders` | Creer une commande. |
| `GET` | `/api/orders/my` | Voir mes commandes. |

### Reservations

| Methode | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/bookings` | Creer une reservation. |
| `GET` | `/api/bookings/my` | Voir mes reservations. |
| `GET` | `/api/bookings` | Lister les reservations, admin uniquement. |
| `PUT` | `/api/bookings/{id}/status` | Modifier le statut, admin uniquement. |

### Administration

| Methode | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/admin/dashboard` | Statistiques globales. |
| `GET` | `/api/admin/users` | Liste des utilisateurs. |
| `POST` | `/api/admin/users` | Creer un utilisateur. |
| `PUT` | `/api/admin/users/{id}` | Modifier un utilisateur. |
| `DELETE` | `/api/admin/users/{id}` | Supprimer un utilisateur. |
| `GET` | `/api/admin/maintenance` | Lister les taches de maintenance. |
| `POST` | `/api/admin/maintenance` | Creer une tache de maintenance. |

## Structure du projet

```text
CampingTN/
|-- README.md
`-- camping-tunisia/
    |-- Dockerfile
    |-- docker-compose.yml
    |-- pom.xml
    |-- scripts/
    |   `-- mongo-init.js
    |-- ml-notebooks/
    |   |-- 01_budget_prediction_model.ipynb
    |   |-- 02_recommender_equipment_classifier.ipynb
    |   |-- 03_weather_risk_model.ipynb
    |   `-- ml-api/
    |       |-- app.py
    |       |-- Dockerfile
    |       `-- requirements.txt
    `-- src/main/
        |-- java/com/camping/
        |   |-- config/
        |   |-- controller/
        |   |-- dto/
        |   |-- model/
        |   |-- repository/
        |   |-- security/
        |   `-- service/
        `-- resources/
            |-- application.properties
            `-- templates/index.html
```

## Modeles IA

Le module ML expose plusieurs endpoints Flask :

| Endpoint | Role |
| --- | --- |
| `/health` | Verifier l'etat de l'API et des modeles charges. |
| `/predict/budget` | Estimer le budget d'un sejour. |
| `/predict/equipment` | Generer une liste d'equipements. |
| `/predict/weather-risk` | Evaluer le risque meteo. |
| `/recommend/centers` | Recommander des centres. |
| `/analytics/regional` | Retourner des statistiques regionales. |
| `/analytics/evolution` | Retourner l'evolution historique. |

Si les fichiers `.pkl` ne sont pas presents, l'API utilise des regles metier de fallback pour continuer a fonctionner.

## Workflow Git

```bash
git status
git add .
git commit -m "docs: update project documentation"
git push origin <branche>
```

Convention conseillee :

| Type | Usage |
| --- | --- |
| `feat` | Nouvelle fonctionnalite. |
| `fix` | Correction de bug. |
| `docs` | Documentation. |
| `style` | Formatage sans changement fonctionnel. |
| `refactor` | Refactorisation. |
| `test` | Tests. |
| `chore` | Maintenance technique. |

## Licence

Projet academique / demonstrateur. Ajouter une licence officielle si le projet doit etre publie ou reutilise.
