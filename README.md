# UniRide - backend

Backend de UniRide, une application de covoiturage pensée pour les étudiants. Le service gère les comptes, les trajets, les réservations et les informations associées aux conducteurs et aux passagers.

UniRide a été réalisé en équipe. Ce dépôt contient l'API et les services métier ; le frontend et les fichiers de déploiement sont gérés dans des dépôts séparés.

## Fonctionnalités

D'après la documentation utilisateur du projet, l'application permet notamment de :

- créer un compte et se connecter avec un identifiant ou une adresse e-mail ;
- gérer les profils conducteur et passager ;
- déposer des documents justificatifs, soumis à une validation administrative pour accéder aux statuts correspondants ;
- créer des trajets ponctuels ou récurrents ;
- rechercher et réserver un trajet ;
- consulter les trajets proposés ou les réservations effectuées ;
- gérer les informations d'un véhicule ;
- noter un conducteur à la fin d'un trajet.

Le backend regroupe ses routes dans plusieurs blueprints : utilisateurs, administration, trajets, adresses, véhicules, réservations et informations générales.

## Technologies

- Python 3.11 ou supérieur
- Flask
- Flask-JWT-Extended pour les jetons d'authentification stockés dans des cookies
- PostgreSQL (`psycopg2`)
- Redis pour les tâches et le cache
- Google Maps pour les fonctions liées aux adresses et aux trajets
- Flask-Mail pour l'envoi d'e-mails
- Pytest pour les tests

## Prérequis

- Python 3.11 ou supérieur
- PostgreSQL
- Redis
- Un compte et une clé Google Maps si les fonctions correspondantes sont utilisées
- Un serveur SMTP si l'envoi d'e-mails est activé
- Un certificat TLS et sa clé privée pour le lancement HTTPS prévu par le script actuel

Le schéma SQL et les données d'initialisation sont disponibles dans le dépôt [UniRide-DEPLOYMENT](https://github.com/nayren23/UniRide-DEPLOYMENT), dans `db-script/`.

## Installation locale

Depuis la racine du dépôt :

```bash
python -m venv .venv
```

Activer l'environnement virtuel :

```bash
# Linux / macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Installer le backend et ses dépendances :

```bash
python -m pip install --upgrade pip
python -m pip install .
```

Pour installer également les dépendances de développement et les outils de test :

```bash
python -m pip install ".[dev]"
```

## Configuration

Le backend charge ses paramètres depuis les variables d'environnement avec `python-dotenv`. Pour un lancement local, créer un fichier `.env` à la racine du dépôt. Ce fichier ne doit pas être ajouté à Git.

La configuration couvre les groupes de paramètres suivants :

| Groupe | Variables principales |
|---|---|
| Base de données | `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PWD` |
| JWT et cookies | `SECRET_KEY`, `JWT_SECRET_KEY`, `JWT_SALT`, `JWT_ACCESS_TOKEN_EXPIRES`, `JWT_ACCESS_TOKEN_REFRESH`, `JWT_REFRESH_TOKEN_EXPIRES` |
| E-mail | `MAIL_SERVER`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_EXPIRATION` |
| Redis | `RQ_REDIS_URL`, `CACHE_REDIS_HOST`, `CACHE_REDIS_PORT`, `CACHE_REDIS_PASSWORD`, `CACHE_REDIS_DB`, `CACHE_TYPE` |
| Google Maps | `GOOGLE_API_KEY`, `ROUTE_CHECKER` |
| Documents | `PFP_UPLOAD_FOLDER`, `LICENSE_UPLOAD_FOLDER`, `ID_CARD_UPLOAD_FOLDER`, `SCHOOL_CERTIFICATE_UPLOAD_FOLDER`, `INSURANCE_UPLOAD_FOLDER`, `MAX_CONTENT_LENGTH` |
| Application | `FRONT_END_URL`, `FLASK_HOST`, `FLASK_PORT`, `FLASK_DEBUG` |
| Université et trajets | `UNIVERSITY_EMAIL_DOMAIN`, `UNIVERSITY_STREET_NUMBER`, `UNIVERSITY_STREET_NAME`, `UNIVERSITY_POSTAL_CODE`, `UNIVERSITY_CITY`, `RATE_PER_KM`, `COST_PER_KM`, `BASE_RATE`, `ACCEPT_TIME_DIFFERENCE_MINUTES` |
| Certificats | `CERTIFICATE_CRT_FOLDER`, `CERTIFICATE_KEY_FOLDER` |

Les durées de jeton, les limites d'upload et les paramètres propres à l'application doivent également être renseignés. Les valeurs dépendent de l'environnement utilisé : ne pas copier des secrets d'un autre déploiement.

## Démarrer l'API

Le script d'entrée enregistre les blueprints puis démarre Flask avec le certificat et la clé TLS configurés :

```bash
python uniride_sme/rest_api.py
```

Les chemins des certificats sont résolus à partir du dossier `uniride_sme/`. L'adresse d'écoute et le port sont définis par `FLASK_HOST` et `FLASK_PORT`.

> À vérifier avant de construire l’image : `pyproject.toml` déclare Python `>3.10`, alors que le Dockerfile utilise actuellement `python:3.10`. Les deux fichiers doivent être alignés pour garantir une installation cohérente.

## Tests

Les tests sont situés dans `test/unit/`. Installer les dépendances de développement puis lancer :

```bash
pytest
```

Les tests nécessitent une configuration adaptée à l'environnement de test, notamment pour les variables utilisées par l'application.

## Dépôts associés

- [UniRide-SApp](https://github.com/nayren23/UniRide-SApp) - frontend Angular
- [UniRide-DEPLOYMENT](https://github.com/nayren23/UniRide-DEPLOYMENT) - Docker Compose, schéma et données d'initialisation

## Équipe

Projet réalisé avec Yassine Hamidi, Ayoub Bouaziz, Steven Yang et Grégoire Faure.

## Avant une mise en ligne publique

UniRide traite des informations de profil et permet le dépôt de documents justificatifs. Le dépôt actuel est un projet applicatif universitaire ; une mise en ligne ouverte nécessite une revue de sécurité et de confidentialité, une configuration de production dédiée et une gestion stricte des documents téléversés. Le fichier Docker Compose du dépôt de déploiement ne doit pas être exposé tel quel à Internet sans cette revue.
