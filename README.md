# TimeLab - Plateforme Complète de Productivité

<div align="center">

[![React Version](https://img.shields.io/badge/React-19.2-61DAFB?logo=react)](https://react.dev)
[![Laravel Version](https://img.shields.io/badge/Laravel-12.0-FF2D20?logo=laravel)](https://laravel.com)
[![PHP Version](https://img.shields.io/badge/PHP-8.2%2B-777BB4?logo=php)](https://www.php.net)
[![MySQL Version](https://img.shields.io/badge/MySQL-8.0%2B-4479A1?logo=mysql)](https://www.mysql.com)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Une plateforme web complète de productivité** combinant plusieurs techniques de gestion du temps avec des fonctionnalités de gamification pour aider les utilisateurs à travailler plus intelligemment.

[Fonctionnalités](#fonctionnalités) • [Architecture](#architecture) • [Installation](#installation) • [Démarrage Rapide](#démarrage-rapide) • [Structure](#structure-du-projet)

</div>

---

## Vue d'ensemble

**TimeLab** est une plateforme de productivité complète composée d'un **backend Laravel** et d'une **application web React**. Elle unifie plusieurs méthodologies reconnues :

- **Minuteur Pomodoro** — Sessions de travail concentrées avec pauses personnalisables
- **Time Blocking** — Planification visuelle de la journée avec détection des conflits
- **Matrice Eisenhower** — Priorisation intelligente des tâches (urgent/important)
- **Loi de Parkinson** — Défis de dactylographie et tests de précision sous pression
- **Gamification Complète** — Points, badges, niveaux, classements et séries

La plateforme est conçue pour créer des applications de productivité robustes, des trackers d'habitudes et des outils de gestion du temps performants.

---

## 🎯 Fonctionnalités Principales

### ⏱️ Gestion Pomodoro
- Démarrer/mettre en pause/interrompre les sessions de travail et pause
- Durées configurables (champ de saisie interactif)
- Suivi des statistiques quotidiennes
- Système de séries de cohérence
- Historique des sessions avec analyse

### 📅 Time Blocking
- Calendrier visuel par horaires (8h - 20h)
- Planification par drag-and-drop
- Catégories de tâches avec 10+ couleurs
- Détection automatique des conflits
- Statistiques quotidiennes et hebdomadaires
- Suivi des tâches terminées

### 📊 Matrice Eisenhower
- Classification 2x2 : Urgent/Important
- 3 niveaux de difficulté progressive
- Quiz interactif avec retours en temps réel
- Suivi de la progression et de la maîtrise
- Points et récompenses pour les bonnes réponses

### ⌨️ Défis Parkinson's Law
Trois types de défis pour surmonter la procrastination :
- **Tests de Dactylographie** — Vitesse et précision
- **Vrai ou Faux Blitz** — 10 questions rapides (5 sec chacune)
- **Planification de Tâches** — Exercices de priorité

### 🏆 Système de Gamification Complet
- **Système de Points** — Attribuer et suivre les points dans les activités
- **Badges** — Débloquer des réalisations (Premier Pomodoro, Semaine Parfaite, etc.)
- **Niveaux** — Progresser à travers les niveaux d'expérience
- **Classements** — Tableaux des scores globaux
- **Séries** — Suivi de la cohérence quotidienne
- **Animations et Récompenses Visuelles** — Confettis et notifications en temps réel

### 👤 Authentification et Gestion Utilisateur
- Inscription et connexion sécurisées
- Authentification par JWT tokens
- Profils utilisateur avec statistiques
- Persistance de session

---

## 🛠️ Stack Technologique

### Backend (API REST)
| Composant | Technologie | Version |
|-----------|-----------|---------|
| **Framework** | Laravel | 12.0 |
| **Langage** | PHP | 8.2+ |
| **Base de données** | MySQL | 8.0+ |
| **Authentification** | Laravel Sanctum | 4.0 |
| **Tests** | PHPUnit | 11.5 |
| **Formatage Code** | Laravel Pint | — |

### Frontend (Application Web)
| Composant | Technologie | Version |
|-----------|-----------|---------|
| **Bibliothèque UI** | React | 19.2 |
| **Langage** | TypeScript | 5.9+ |
| **Build Tool** | Vite | 7.2 |
| **CSS Framework** | Tailwind CSS | 4.1 |
| **Routage** | React Router | 7.13 |
| **Client HTTP** | Axios | 1.13 |
| **Animations** | React Confetti | 6.4 |

---

## 📋 Prérequis

- **PHP 8.2+**
- **Composer**
- **MySQL 8.0+**
- **Node.js 18+**
- **npm ou yarn**
- **Git**

---

## 🚀 Installation et Configuration

### Étape 1 : Cloner le Référentiel

```bash
git clone <repository-url>
cd TimeLab
```

### Étape 2 : Configuration du Backend

```bash
# Accéder au répertoire backend
cd timelab_backend

# Installer les dépendances PHP
composer install

# Installer les dépendances npm (pour les assets)
npm install
```

#### Configuration de l'Environnement Backend

```bash
# Copier le fichier d'exemple d'environnement
cp .env.example .env

# Générer la clé d'application
php artisan key:generate
```

Mettez à jour `.env` avec vos paramètres de base de données :

```env
APP_NAME=TimeLab
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3308
DB_DATABASE=timetable
DB_USERNAME=root
DB_PASSWORD=123456

SANCTUM_STATEFUL_DOMAINS=localhost:3000

QUEUE_CONNECTION=database
CACHE_DRIVER=database
SESSION_DRIVER=database
```

#### Configuration de la Base de Données

```bash
# Exécuter les migrations
php artisan migrate --force

# (Optionnel) Remplir la base de données avec des données d'exemple
php artisan db:seed
```

#### Construire les Assets du Backend

```bash
npm run build
```

### Étape 3 : Configuration du Frontend

```bash
# Revenir à la racine et accéder au répertoire frontend
cd ../timelab_frontend

# Installer les dépendances
npm install
```

Aucune configuration d'environnement supplémentaire n'est requise pour le frontend. L'API est configurée par défaut pour se connecter à `http://localhost:8000/api`.

---

## 🎬 Démarrage Rapide

### Lancer l'Application Complète

#### Option 1 : Lancer Backend et Frontend Séparément

**Terminal 1 - Démarrer le Backend :**
```bash
cd timelab_backend

# Lancer le serveur complet (serveur + queue + logs + Vite)
composer run dev

# Ou juste le serveur :
php artisan serve
```

L'API sera disponible à : `http://localhost:8000/api`

**Terminal 2 - Démarrer le Frontend :**
```bash
cd timelab_frontend

# Démarrer le serveur de développement
npm run dev
```

L'application sera accessible à : `http://localhost:5173`

#### Option 2 : Construire et Servir la Production

```bash
# Backend
cd timelab_backend
npm run build
php artisan serve

# Frontend (dans un autre terminal)
cd timelab_frontend
npm run build
npm run preview
```

### Premiers Pas dans l'Application

1. **Créer un compte** — Accédez à l'écran d'inscription
   ```
   Email : votre_email@example.com
   Mot de passe : sécurisé123
   ```

2. **Explorer le Dashboard** — Aperçu de votre activité et statistiques

3. **Choisir une technique de productivité** :
   - **Pomodoro** : Sessions de travail structurées de 25 minutes
   - **Time Blocking** : Planification visuelle quotidienne
   - **Eisenhower** : Matrice de priorisation (Urgent/Important)
   - **Parkinson** : Défis pour vaincre la procrastination

### Requêtes API d'Exemple

#### S'Enregistrer

```bash
curl -X POST http://localhost:8000/api/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jean Dupont",
    "email": "jean@example.com",
    "password": "motdepasse123",
    "password_confirmation": "motdepasse123"
  }'
```

**Réponse :**
```json
{
  "user": {
    "id": 1,
    "name": "Jean Dupont",
    "email": "jean@example.com"
  },
  "token": "1|abc123xyz..."
}
```

#### Démarrer une Session Pomodoro

```bash
curl -X POST http://localhost:8000/api/pomodoro/start \
  -H "Authorization: Bearer VOTRE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "work",
    "duration": 25
  }'
```

#### Obtenir les Statistiques Utilisateur

```bash
curl -X GET http://localhost:8000/api/stats \
  -H "Authorization: Bearer VOTRE_TOKEN"
```

---

## 📚 Documentation API

### Authentification

Tous les endpoints protégés nécessitent un jeton Bearer dans l'en-tête Authorization :

```
Authorization: Bearer {token}
```

### Endpoints Principaux

#### **Authentification** (`/api`)
| Méthode | Point de Terminaison | Description |
|--------|----------|-------------|
| POST | `/register` | Créer un nouvel utilisateur |
| POST | `/login` | Connexion utilisateur |
| POST | `/logout` | Déconnexion utilisateur |
| GET | `/user` | Obtenir le profil utilisateur actuel |

#### **Pomodoro** (`/api/pomodoro/`)
| Méthode | Point de Terminaison | Description |
|--------|----------|-------------|
| POST | `/start` | Démarrer une nouvelle session |
| POST | `/complete` | Marquer une session comme complétée |
| POST | `/interrupt` | Interrompre la session actuelle |
| GET | `/sessions` | Obtenir toutes les sessions |
| GET | `/sessions/today` | Obtenir les sessions d'aujourd'hui |
| GET | `/streaks` | Obtenir les séries de cohérence |
| GET | `/stats` | Obtenir les statistiques Pomodoro |

#### **Time Blocking** (`/api/time-blocks/`)
| Méthode | Point de Terminaison | Description |
|--------|----------|-------------|
| GET | `/` | Lister tous les blocs de temps |
| POST | `/` | Créer un bloc de temps |
| PATCH | `/{id}` | Mettre à jour un bloc de temps |
| DELETE | `/{id}` | Supprimer un bloc de temps |
| POST | `/bulk-update` | Mettre à jour plusieurs blocs |
| GET | `/time-blocks-statistics` | Obtenir les statistiques |

#### **Matrice Eisenhower** (`/api/eisenhower/`)
| Méthode | Point de Terminaison | Description |
|--------|----------|-------------|
| GET | `/tasks` | Lister toutes les tâches |
| GET | `/next` | Obtenir la prochaine tâche à pratiquer |
| POST | `/submit` | Soumettre une tentative |
| GET | `/progress` | Progression de l'utilisateur |
| POST | `/reset` | Réinitialiser la progression |

#### **Loi de Parkinson** (`/api/parkinson/`)
| Méthode | Point de Terminaison | Description |
|--------|----------|-------------|
| GET | `/challenges` | Lister les défis |
| POST | `/challenges` | Créer un défi |
| POST | `/challenges/{id}/start` | Démarrer un défi |
| POST | `/challenges/{id}/complete` | Terminer un défi |
| GET | `/typing/texts` | Obtenir les textes de dactylographie |
| GET | `/typing/stats` | Obtenir les statistiques |

#### **Gamification** (`/api`)
| Méthode | Point de Terminaison | Description |
|--------|----------|-------------|
| GET | `/stats` | Obtenir les statistiques utilisateur |
| GET | `/leaderboard` | Classement global |
| GET | `/user-badges` | Badges gagnés de l'utilisateur |
| GET | `/gamification/badges` | Tous les badges disponibles |
| GET | `/level` | Niveau actuel de l'utilisateur |
| GET | `/points-history` | Historique des points utilisateur |
| POST | `/award-points` | Attribuer des points à un utilisateur |

Pour voir la documentation complète du backend, consultez [timelab_backend/README.md](timelab_backend/README.md).

---

## 🏗️ Architecture

### Vue d'Ensemble Générale

```
┌─────────────────────────────┐
│   Application React         │
│   (timelab_frontend)        │
│  - Pages & Composants      │
│  - Gestion d'état          │
│  - Interface utilisateur   │
└──────────────┬──────────────┘
               │ API REST (HTTP/JSON)
               │ Authorization: Bearer {token}
┌──────────────▼──────────────┐
│   Backend Laravel           │
│   (timelab_backend)         │
│  - API REST                │
│  - Authentification        │
│  - Logique métier          │
│  - Base de données         │
└──────────────┬──────────────┘
               │
┌──────────────▼──────────────┐
│   MySQL Database            │
│  - Utilisateurs            │
│  - Sessions Pomodoro       │
│  - Blocs de temps          │
│  - Données de gamification │
└─────────────────────────────┘
```

### Architecture du Backend

**Pattern : MVC avec Couche de Service**

- **Models (Eloquent ORM)** — Structure et relations de base de données
- **Controllers** — Traitement des requêtes et réponses HTTP
- **Services** — Encapsulation de la logique métier complexe
- **Routes** — Définition des endpoints API

### Architecture du Frontend

**Pattern : Component-Based avec Context API**

- **Pages** — Composants principaux (Dashboard, Pomodoro, TimeBlocking, etc.)
- **Components** — Composants réutilisables (formulaires, sliders, etc.)
- **Services** — Appels API (api.ts, parkinsonService.ts)
- **Hooks** — Logic réutilisable (useParkinson)
- **Context** — Gestion de l'état global (AuthContext)

### Flux d'Authentification

```
1. Utilisateur s'inscrit/se connecte
        ↓
2. Backend génère un token JWT
        ↓
3. Frontend stocke le token dans localStorage
        ↓
4. Frontend envoie le token dans l'en-tête Authorization
        ↓
5. Backend vérifie le token avec Sanctum
        ↓
6. Requête autorisée
```

### Schéma de Base de Données

```
Utilisateurs (1) ←→ (Plusieurs) Sessions Pomodoro
Utilisateurs (1) ←→ (Plusieurs) Blocs de Temps
Utilisateurs (1) ←→ (Plusieurs) Points
Utilisateurs (1) ←→ (Plusieurs) Tâches Eisenhower
Utilisateurs (1) ←→ (Plusieurs) Badges (via UserBadges)
Utilisateurs (1) ←→ (1) Niveau
```

---

## 📂 Structure du Projet

```
TimeLab/
├── timelab_backend/                 # API REST Laravel
│   ├── app/
│   │   ├── Http/Controllers/        # Contrôleurs API
│   │   ├── Models/                  # Modèles Eloquent
│   │   └── Services/                # Logique métier
│   ├── database/
│   │   ├── migrations/              # Schéma de base de données
│   │   ├── seeders/                 # Données de test
│   │   └── factories/               # Fabriques de test
│   ├── routes/
│   │   └── api.php                  # Routes API
│   ├── tests/                       # Tests PHPUnit
│   ├── config/                      # Configuration
│   ├── storage/                     # Logs, cache
│   ├── public/                      # Fichiers publics
│   ├── .env.example                 # Variables d'environnement
│   └── README.md                    # Documentation backend
│
└── timelab_frontend/                # Application React
    ├── src/
    │   ├── components/              # Composants React réutilisables
    │   │   ├── auth/               # Formulaires de connexion/inscription
    │   │   ├── eisenhower/         # Composants Eisenhower
    │   │   ├── Parkinson/          # Composants Parkinson
    │   │   ├── pomodoro/           # Composants Pomodoro
    │   │   ├── timeBlocking/       # Composants Time Blocking
    │   │   └── layout/             # Layouts et protection des routes
    │   │
    │   ├── pages/                  # Pages principales
    │   │   ├── Dashboard.tsx       # Aperçu et statistiques
    │   │   ├── Pomodoro.tsx        # Chronomètre Pomodoro
    │   │   ├── TimeBlocking.tsx    # Calendrier de planification
    │   │   ├── Eisenhower.tsx      # Entraînement Eisenhower
    │   │   ├── ParkinsonHub.tsx    # Hub des défis Parkinson
    │   │   ├── Login.tsx           # Connexion
    │   │   └── Register.tsx        # Inscription
    │   │
    │   ├── context/
    │   │   └── AuthContext.tsx     # Gestion authentification
    │   │
    │   ├── hooks/
    │   │   └── useParkinson.ts     # Hook personnalisé
    │   │
    │   ├── services/
    │   │   ├── api.ts              # Instance Axios
    │   │   └── parkinsonService.ts # Appels API Parkinson
    │   │
    │   ├── data/
    │   │   └── challengeTypes.ts   # Définitions des défis
    │   │
    │   ├── App.tsx                 # Configuration routage
    │   ├── main.tsx                # Point d'entrée
    │   └── index.css               # Styles globaux
    │
    ├── index.html                  # Template HTML
    ├── vite.config.ts              # Config Vite
    ├── tailwind.config.ts          # Config Tailwind
    ├── tsconfig.json               # Config TypeScript
    ├── package.json                # Dépendances
    └── README.md                    # Documentation frontend
```

---

## 🔧 Développement

### Scripts Backend

```bash
# Démarrer le serveur complet (recommandé pour le développement)
composer run dev

# Démarrer juste le serveur
php artisan serve

# Exécuter tous les tests
composer run test

# Formater le code
composer run format

# Vérifier le style du code
composer run lint

# Lancer Laravel Tinker (shell interactif)
php artisan tinker

# Afficher les logs en temps réel
php artisan pail
```

### Scripts Frontend

```bash
# Démarrer le serveur de développement
npm run dev

# Construire pour la production
npm run build

# Aperçu de la build production
npm run preview

# Vérifier la qualité du code
npm run lint
```

### Commandes de Base de Données

```bash
# Exécuter toutes les migrations
php artisan migrate

# Migrations fraîches (supprimer et recréer)
php artisan migrate:fresh

# Annuler les migrations
php artisan migrate:rollback

# Remplir la base de données avec des données de test
php artisan db:seed
```

---

## 🎨 Personnalisation

### Modifier les Durées Pomodoro

Éditez `timelab_frontend/src/pages/Pomodoro.tsx` :

```typescript
const SESSION_DURATION = 25 * 60;  // 25 minutes
const SHORT_BREAK = 5 * 60;        // 5 minutes
const LONG_BREAK = 15 * 60;        // 15 minutes
```

### Modifier le Thème

Éditez `timelab_frontend/tailwind.config.ts` pour personnaliser :
- Palette de couleurs
- Espacements
- Ombres

---

## 🔒 Sécurité

### Frontend
- Tokens JWT stockés dans localStorage
- Routes protégées avec redirection vers connexion
- TypeScript pour la sécurité des types

### Backend
- Authentification par Laravel Sanctum
- Validation des entrées utilisateur
- Protection CSRF avec tokens
- Chiffrement des mots de passe

---

## 🐛 Troubleshooting

### Backend

**Erreur de Connexion à la Base de Données**
- Vérifiez que MySQL s'exécute sur le port 3308
- Confirmez les identifiants dans `.env`
- Exécutez `php artisan migrate --force`

**Problèmes de Permission**
```bash
chmod -R 775 storage bootstrap/cache
```

**Problèmes CORS**
- Vérifiez `config/cors.php`
- Assurez-vous que `SANCTUM_STATEFUL_DOMAINS` inclut `localhost:5173`

### Frontend

**Le frontend ne peut pas se connecter à l'API**
- Vérifiez que le backend s'exécute sur `http://localhost:8000`
- Consultez la console du navigateur pour les erreurs CORS
- Vérifiez le token dans localStorage

**Les tokens expirent**
- Les tokens Sanctum n'expirent pas par défaut
- Pour implémenter l'expiration, modifiez `config/sanctum.php`

---

## 📖 Documentation Supplémentaire

- [Documentation Backend Détaillée](timelab_backend/README.md) — API, installation, architecture
- [Documentation Frontend Détaillée](timelab_frontend/README.md) — Composants, structure, personnalisation

---

## 🤝 Contribution

1. Forker le projet
2. Créer une branche de fonctionnalité (`git checkout -b feature/amazing-feature`)
3. Commiter vos modifications (`git commit -m 'Add amazing feature'`)
4. Pousser vers la branche (`git push origin feature/amazing-feature`)
5. Ouvrir une Pull Request



## 📄 Licence

Ce projet est sous licence MIT. Voir [LICENSE](LICENSE) pour plus de détails.

---


## 🎓 Ressources Utiles

### Méthodologies de Productivité
- [Technique Pomodoro](https://en.wikipedia.org/wiki/Pomodoro_Technique)
- [Matrice Eisenhower](https://fr.wikipedia.org/wiki/Matrice_d%27Eisenhower)
- [Loi de Parkinson](https://fr.wikipedia.org/wiki/Loi_de_Parkinson)
- [Time Blocking](https://www.timeblocking.com/)
- [Gamification](https://gamification.org/)


