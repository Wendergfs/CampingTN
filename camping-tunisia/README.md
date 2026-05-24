# CampingTN - Module applicatif

Ce dossier contient l'application principale CampingTN :

- backend Java Spring Boot ;
- frontend Thymeleaf servi par Spring Boot ;
- base MongoDB ;
- API Python Flask pour les predictions IA ;
- configuration Docker Compose.

## Lancement rapide

```bash
docker compose up --build
```

URLs principales :

| Service | URL |
| --- | --- |
| Web app | `http://localhost:8080` |
| ML API | `http://localhost:5000/health` |
| Mongo Express | `http://localhost:8081` |

## Lancement manuel

```bash
# Terminal 1 - MongoDB selon application.properties
mongod --dbpath ./data --port 27018

# Terminal 2 - API ML
cd ml-notebooks/ml-api
pip install -r requirements.txt
python app.py

# Terminal 3 - Spring Boot
mvn clean spring-boot:run
```

## Variables importantes

| Cle | Description |
| --- | --- |
| `spring.data.mongodb.uri` | Connexion MongoDB. |
| `spring.data.mongodb.database` | Base utilisee par Spring Data. |
| `jwt.secret` | Signature des tokens JWT. |
| `jwt.expiration` | Expiration des tokens. |
| `ml.api.url` | URL de l'API Flask. |
| `app.admin-signup-code` | Code de creation admin. |

## Structure technique

```text
camping-tunisia/
|-- Dockerfile
|-- docker-compose.yml
|-- pom.xml
|-- scripts/
|   `-- mongo-init.js
|-- ml-notebooks/
|   |-- *.ipynb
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

## Documentation complete

La documentation projet complete est disponible dans le README racine :

```text
../README.md
```
