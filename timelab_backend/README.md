# TimeLab Backend

<div align="center">

[![PHP Version](https://img.shields.io/badge/PHP-8.2%2B-777BB4?logo=php)](https://www.php.net)
[![Laravel Version](https://img.shields.io/badge/Laravel-12.0-FF2D20?logo=laravel)](https://laravel.com)
[![MySQL Version](https://img.shields.io/badge/MySQL-8.0%2B-4479A1?logo=mysql)](https://www.mysql.com)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Une **API backend de productivité** complète combinant plusieurs techniques de gestion du temps avec des fonctionnalités de gamification pour aider les utilisateurs à travailler plus intelligemment.

[Fonctionnalités](#fonctionnalités) • [Stack Technologique](#stack-technologique) • [Installation](#installation) • [Documentation API](#documentation-api) • [Architecture](#architecture)

</div>

---

## Vue d'ensemble

**TimeLab Backend** est une API REST construite avec **Laravel 12** qui unifie plusieurs méthodologies de productivité sous une plateforme puissante :

- **Minuteur Pomodoro** — Suivez les sessions de travail concentré avec des intervalles de pause personnalisables
- **Matrice Eisenhower** — Priorisez les tâches par urgence et importance
- **Loi de Parkinson** — Complétez des défis de dactylographie pour améliorer la précision sous pression
- **Time Blocking** — Planifiez et gérez votre journée avec détection des conflits
- **Gamification** — Gagnez des points, des badges et montez de niveau tout en construisant des séries

Parfait pour créer des applications de productivité, des trackers d'habitudes et des outils de gestion du temps.

---

## Fonctionnalités

### ⏱️ Gestion Pomodoro
- Démarrer/mettre en pause/interrompre les sessions de travail et pause (durées personnalisables)
- Suivre les statistiques quotidiennes Pomodoro
- Construire des séries de cohérence
- Historique des sessions et analyses

### 📊 Matrice Eisenhower
- Organiser les tâches en 4 quadrants (Urgent/Important)
- Pratiquer la prise de décision avec des quiz interactifs
- Suivre la progression et la maîtrise
- Réinitialiser et recommencer les défis

### ⌨️ Défis de la Loi de Parkinson
- Tests de vitesse et de précision de dactylographie
- Défis basés sur du texte chronométrés
- Statistiques et dossiers de performance
- Progression de la difficulté

### 🗓️ Time Blocking
- Créer et gérer des blocs de temps
- Détection automatique des conflits
- Opérations en masse pour une planification efficace
- Statistiques quotidiennes et hebdomadaires

### 🏆 Système de Gamification
- **Système de Points** — Attribuer et suivre les points dans les activités
- **Badges** — Débloquer des réalisations (ex: "Premier Pomodoro", "Semaine Parfaite")
- **Niveaux** — Progresser à travers les niveaux d'expérience
- **Classements** — Classements globaux et compétition
- **Séries** — Suivi de la cohérence (séries Pomodoro quotidiennes, etc.)

### 👤 Gestion des Utilisateurs
- Authentification basée sur les jetons (Laravel Sanctum)
- Profils et statistiques utilisateur
- Connexion/déconnexion sécurisée
- Gestion des sessions

---

## Stack Technologique

| Composant | Technologie | Version |
|-----------|-----------|---------|
| **Framework** | Laravel | 12.0 |
| **Langage** | PHP | 8.2+ |
| **Base de données** | MySQL | 8.0+ |
| **Authentification** | Laravel Sanctum | 4.0 |
| **Tests** | PHPUnit | 11.5 |
| **Formatage Code** | Laravel Pint | - |
| **Gestionnaire Dépendances** | Composer | - |

### Dépendances Principales
- **laravel/sanctum** - Authentification par jeton API
- **phpunit/phpunit** - Framework de tests
- **laravel/tinker** - REPL pour le débogage
- **mockery/mockery** - Bibliothèque de mocks
- **fakerphp/faker** - Génération de données de test

---

## Installation

### Prérequis
- **PHP 8.2+**
- **Composer**
- **MySQL 8.0+**
- **Node.js & npm** (pour les assets frontend)
- **Git**

### Étape 1 : Cloner le Référentiel
```bash
git clone <repository-url>
cd timelab_backend
```

### Étape 2 : Installer les Dépendances
```bash
composer install
npm install
```

### Étape 3 : Configuration de l'Environnement
```bash
# Copier le fichier d'exemple d'environnement
cp .env.example .env

# Générer la clé d'application
php artisan key:generate
```

Mettez à jour `.env` avec vos identifiants de base de données :
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3308
DB_DATABASE=timetable
DB_USERNAME=root
DB_PASSWORD=123456

SANCTUM_STATEFUL_DOMAINS=localhost:3000
```

### Étape 4 : Configuration de la Base de Données
```bash
# Exécuter les migrations
php artisan migrate --force

# (Optionnel) Remplir la base de données avec des données d'exemple
php artisan db:seed
```

### Étape 5 : Construire les Assets
```bash
npm run build
```

### Étape 6 : Démarrer le Serveur de Développement
```bash
# Environnement de développement complet (serveur + queue + logs + Vite)
composer run dev

# Ou démarrer juste le serveur
php artisan serve
```

L'API sera disponible à `http://localhost:8000/api`

---

## Démarrage Rapide

### 1. Créer un Utilisateur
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

### 2. Démarrer une Session Pomodoro
```bash
curl -X POST http://localhost:8000/api/pomodoro/start \
  -H "Authorization: Bearer VOTRE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "work",
    "duration": 25
  }'
```

### 3. Obtenir les Statistiques Utilisateur
```bash
curl -X GET http://localhost:8000/api/stats \
  -H "Authorization: Bearer VOTRE_TOKEN"
```

---

## Documentation API

### Authentification
Tous les endpoints (sauf register/login) nécessitent un jeton Bearer dans l'en-tête Authorization :
```
Authorization: Bearer {token}
```

### Endpoints Principaux

#### **Authentification** (`/api`)
| Méthode | Point de Terminaison | Description |
|--------|----------|-------------|
| POST | `/register` | Créer un nouvel utilisateur |
| POST | `/login` | Connexion utilisateur (retourne le jeton) |
| POST | `/logout` | Déconnexion utilisateur |
| GET | `/user` | Obtenir le profil utilisateur actuel |

#### **Pomodoro** (`/api/pomodoro/`)
| Méthode | Point de Terminaison | Description |
|--------|----------|-------------|
| POST | `/start` | Démarrer une nouvelle session (travail/pause/pause_longue) |
| POST | `/complete` | Marquer une session comme complétée |
| POST | `/interrupt` | Interrompre la session actuelle |
| GET | `/sessions` | Obtenir toutes les sessions |
| GET | `/sessions/today` | Obtenir les sessions d'aujourd'hui |
| GET | `/streaks` | Obtenir les séries de cohérence |
| GET | `/stats` | Obtenir les statistiques Pomodoro |

#### **Blocs de Temps** (`/api/time-blocks/`)
| Méthode | Point de Terminaison | Description |
|--------|----------|-------------|
| GET | `/` | Lister tous les blocs de temps |
| GET | `/{id}` | Obtenir un bloc de temps spécifique |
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
| POST | `/challenges/{id}/start` | Démarrer un défi spécifique |
| POST | `/challenges/{id}/complete` | Terminer un défi |
| GET | `/typing/texts` | Obtenir les textes de dactylographie |
| GET | `/typing/stats` | Obtenir les statistiques de dactylographie |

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

Pour des exemples détaillés de requête/réponse, voir [API_DOCS.md](API_DOCS.md) (si disponible).

---

## Structure du Projet

```
timelab_backend/
├── app/
│   ├── Http/
│   │   └── Controllers/              # Gestionnaires de requêtes
│   │       ├── AuthController.php           # Authentification
│   │       ├── PomodoroController.php       # Sessions Pomodoro
│   │       ├── TimeBlockController.php      # Blocs de temps
│   │       ├── EisenhowerController.php     # Matrice Eisenhower
│   │       ├── ParkinsonController.php      # Défis Parkinson
│   │       ├── TypingChallengeController.php # Tests de dactylographie
│   │       ├── GamificationController.php   # Stats & classements
│   │       ├── PointsController.php         # Gestion des points
│   │       └── UserController.php           # Profils utilisateur
│   │
│   ├── Models/                      # Modèles de base de données
│   │   ├── User.php
│   │   ├── PomodoroSession.php
│   │   ├── TimeBlock.php
│   │   ├── EisenhowerTask.php
│   │   ├── TypingChallenge.php
│   │   ├── Badge.php
│   │   ├── Level.php
│   │   └── Point.php
│   │
│   └── Services/                    # Logique métier
│       ├── PomodoroStreakService.php
│       ├── BadgeService.php
│       ├── LevelService.php
│       └── PointsService.php
│
├── routes/
│   └── api.php                      # Routes API
│
├── database/
│   ├── migrations/                  # Schéma de base de données
│   ├── seeders/                     # Remplisseurs de base de données
│   └── factories/                   # Fabriques de test
│
├── tests/                           # Tests PHPUnit
├── config/                          # Fichiers de configuration
├── storage/                         # Logs, cache, fichiers tmp
└── public/                          # Fichiers publics
```

---

## Architecture

### Modèle de Conception
**MVC avec Couche de Service**

- **Modèles** (Eloquent ORM) — Définir la structure et les relations de base de données
- **Contrôleurs** — Traiter les requêtes et réponses HTTP
- **Services** — Encapsuler la logique métier complexe
- **Routes** — Définir les endpoints API

### Flux d'Authentification
1. L'utilisateur s'enregistre ou se connecte
2. Laravel Sanctum génère un jeton API
3. Le jeton est inclus dans l'en-tête `Authorization: Bearer {token}`
4. Le middleware vérifie le jeton avant de traiter la requête

### Conception de la Base de Données
```
Utilisateurs (1) ←→ (Plusieurs) Sessions Pomodoro
Utilisateurs (1) ←→ (Plusieurs) Blocs de Temps
Utilisateurs (1) ←→ (Plusieurs) Points
Utilisateurs (1) ←→ (Plusieurs) Tâches Eisenhower
Utilisateurs (1) ←→ (Plusieurs) Badges (via UserBadges)
Utilisateurs (1) ←→ (1) Niveau
```

---

## Développement

### Exécuter les Tests
```bash
# Exécuter tous les tests
composer run test

# Exécuter un fichier de test spécifique
php artisan test tests/Feature/PomodoroTest.php

# Exécuter avec couverture
php artisan test --coverage
```

### Formatage du Code
```bash
# Formater le code avec Laravel Pint
composer run format

# Vérifier le style du code
composer run lint
```

### Débogage
```bash
# Lancer Laravel Tinker (shell interactif)
php artisan tinker

# Afficher les logs en temps réel
php artisan pail
```

### Commandes de Base de Données
```bash
# Migrations fraîches (supprimer et recréer)
php artisan migrate:fresh

# Annuler les migrations
php artisan migrate:rollback

# Remplir la base de données
php artisan db:seed
```

---

## Variables d'Environnement

Variables d'environnement clés dans `.env` :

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

---

## Problèmes Courants

### Erreur de Connexion à la Base de Données
Assurez-vous que MySQL s'exécute sur le port 3308 et que les identifiants sont corrects dans `.env`

### Jeton Expiré
Les jetons n'expirent pas par défaut avec Sanctum. Pour implémenter l'expiration, modifiez `config/sanctum.php`

### Problèmes CORS
Configurez CORS dans `config/cors.php` pour autoriser le domaine du frontend

### Erreurs de Permission
Assurez-vous que les répertoires `storage/` et `bootstrap/cache/` sont accessibles en écriture :
```bash
chmod -R 775 storage bootstrap/cache
```

---

## Contribution

1. Créer une branche de fonctionnalité (`git checkout -b feature/amazing-feature`)
2. Committer vos modifications (`git commit -m 'Add amazing feature'`)
3. Pousser vers la branche (`git push origin feature/amazing-feature`)
4. Ouvrir une Pull Request

Veuillez vous assurer que :
- Tous les tests réussissent (`composer run test`)
- Le code est formaté (`composer run format`)
- Les nouvelles fonctionnalités incluent des tests
- Les messages de commit sont clairs et descriptifs

---







