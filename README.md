# Système de Gestion de l'État Civil

Une application web complète pour la gestion de l'état civil avec génération automatique de matricules uniques, enregistrement de tous les événements importants de la vie civile, et gestion des documents d'identité.

## Caractéristiques Principales

- 📋 **Génération automatique de matricules uniques** : Format YYYYMMDD-LIEU-INITIALES-CHECKSUM
- 👤 **Gestion des personnes** : Enregistrement complet des informations civiles
- 📅 **Suivi des événements** : Naissance, mariage, divorce, naissances d'enfants, décès
- 🗂️ **Gestion des documents** : Enregistrement et suivi des documents d'identité
- 👥 **Gestion multi-utilisateurs** : Administrateurs et citoyens
- 🔐 **Authentification et sécurité** : Système d'authentification robuste avec JWT
- 🔍 **Recherche avancée** : Recherche de personnes par matricule, nom, date de naissance
- 📄 **Exports** : Génération de documents PDF et certificats
- 📊 **Historique complet** : Suivi de tous les événements et modifications

## Stack Technologique

- **Backend** : Node.js 16+ + Express.js
- **Frontend** : Angular 14+ + Bootstrap 5
- **Base de données** : MySQL 8.0 / PostgreSQL 12+
- **Authentification** : JWT (JSON Web Tokens)
- **Documentation API** : Swagger/OpenAPI

## Structure du Projet

```
etat-civil-system/
├── backend/                 # API Node.js
│   ├── src/
│   │   ├── config/         # Configuration
│   │   ├── controllers/    # Contrôleurs métier
│   │   ├── models/         # Modèles de données
│   │   ├── routes/         # Routes API
│   │   ├── middleware/     # Middlewares
│   │   ├── services/       # Services métier
│   │   ├── utils/          # Utilitaires
│   │   └── app.js          # Point d'entrée
│   ├── database/           # Scripts et migrations BD
│   ├── tests/              # Tests unitaires
│   ├── .env.example        # Variables d'environnement
│   └── package.json        # Dépendances
│
├── frontend/               # Application Angular
│   ├── src/
│   │   ├── app/
│   │   │   ├── components/ # Composants
│   │   │   ├── services/   # Services
│   │   │   ├── models/     # Modèles TypeScript
│   │   │   └── app.module.ts
│   │   ├── assets/         # Assets statiques
│   │   └── styles/         # CSS global
│   ├── angular.json        # Configuration Angular
│   └── package.json        # Dépendances
│
└── docs/                   # Documentation
    ├── API.md              # Documentation API
    ├── DATABASE.md         # Schéma BD
    └── SETUP.md            # Guide d'installation
```

## Installation Rapide

### Prérequis
- Node.js 16+
- MySQL/PostgreSQL
- Angular CLI
- Git

### Configuration Backend

```bash
cd backend
npm install
cp .env.example .env
# Configurez les variables d'environnement
npm run migrate  # Migration de la base de données
npm start        # Démarre sur http://localhost:3000
```

### Configuration Frontend

```bash
cd frontend
npm install
ng serve
```

L'application sera accessible sur `http://localhost:4200`

## API Endpoints Principaux

### Authentification
- `POST /api/auth/register` - Créer un compte
- `POST /api/auth/login` - Se connecter
- `POST /api/auth/logout` - Se déconnecter

### Personnes
- `GET /api/persons` - Lister les personnes
- `POST /api/persons` - Créer une nouvelle personne
- `GET /api/persons/:id` - Détails d'une personne
- `PUT /api/persons/:id` - Modifier une personne
- `GET /api/persons/search/:matricule` - Rechercher par matricule

### Événements
- `GET /api/events` - Lister les événements
- `POST /api/events` - Créer un événement
- `GET /api/events/:personId` - Événements d'une personne
- `PUT /api/events/:id` - Modifier un événement

### Documents
- `GET /api/documents` - Lister les documents
- `POST /api/documents` - Enregistrer un document
- `DELETE /api/documents/:id` - Supprimer un document

## Format du Matricule

```
YYYYMMDD-LIEU-INITIALES-CHECKSUM
Exemple: 19900515-DZA-MK-7845
```

- **YYYYMMDD** : Date de naissance (8 chiffres)
- **LIEU** : Code du pays/région (3 lettres)
- **INITIALES** : Deux premières lettres du nom de famille
- **CHECKSUM** : 4 chiffres de contrôle (algorithme Luhn modifié)

## Documentation

- [Documentation API Complète](./docs/API.md)
- [Schéma Base de Données](./docs/DATABASE.md)
- [Guide d'Installation Détaillé](./docs/SETUP.md)

## Licence

MIT

## Contributeurs

Développé avec ❤️ pour une gestion efficace et sécurisée de l'état civil.
