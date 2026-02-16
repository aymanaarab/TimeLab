# TimeLab - Frontend

Un application web de productivité complète basée sur les méthodologies de gestion du temps modernes. TimeLab combine le Pomodoro, Time Blocking, la Matrice d'Eisenhower, et les défis Parkinson's Law pour vous aider à gérer votre temps plus efficacement.

> **Gamifiée** • **Interactive** • **Motivante**

## 🎯 Fonctionnalités principales

### 🍅 Pomodoro Timer
- Sessions de travail configurables (25 min par défaut)
- Pauses courtes (5 min) et longues (15 min)
- Système de points et streaks pour la gamification
- Récompenses visuelles et notifications en temps réel
- Animations de confettis à la fin de chaque session

### 📅 Time Blocking
- Calendrier visuel par horaires (8h - 20h)
- Planification par drag-and-drop
- Catégories de tâches avec 10+ couleurs
- Suivi des tâches terminées
- Statistiques quotidiennes et "Journée Parfaite"

### ⚡ Matrice d'Eisenhower
- Outil de priorisation des tâches
- 3 niveaux de difficulté progressive
- Classification 2x2 : Urgent/Pas Urgent × Important/Pas Important
- Retours en temps réel et explications
- Points gagnés pour chaque réponse correcte

### 🚀 Défis Parkinson's Law
Trois types de défis pour surmonter la loi de Parkinson :

- **Défi de Saisie** ⌨️ - Tests de vitesse et de précision
- **Vrai ou Faux Blitz** ⚡ - 10 questions rapides (5 sec chacune)
- **Planification de Tâches** 📋 - Exercices de priorité et d'organisation

### 🎮 Système de Gamification
- **Points & XP** - Gagnez des points en accomplissant des tâches
- **Niveaux** - Progressez à travers les niveaux utilisateur
- **Badges** - Débloquez des succès (Early Bird, Streak Master, Focus Pro, etc.)
- **Classement** - Compétitionnez avec d'autres utilisateurs
- **Streaks** - Bonus quotidiens avec multiplicateurs

### 🔐 Authentification
- Inscription et connexion utilisateur
- Authentification par JWT tokens
- Persistance de session avec localStorage
- Routes protégées pour les utilisateurs authentifiés

## 🛠️ Stack Technique

- **React 19.2** - Bibliothèque UI
- **TypeScript 5.9** - Type-safety
- **Vite 7.2** - Build tool et dev server
- **Tailwind CSS 4.1** - Framework CSS utilitaire
- **React Router 7.13** - Routage côté client
- **Axios 1.13** - Client HTTP
- **React Confetti 6.4** - Animations de célébration

## 📦 Installation

### Prérequis
- Node.js 18+
- npm ou yarn

### Étapes d'installation

```bash
# Cloner le repository
git clone <repository-url>
cd timelab_frontend

# Installer les dépendances
npm install

# Démarrer le serveur de développement
npm run dev

# Construire pour la production
npm run build

# Aperçu de la build production
npm run preview
```

## 🚀 Démarrage rapide

1. **Créer un compte** - Inscrivez-vous sur la page d'enregistrement
2. **Accéder au dashboard** - Explorez un aperçu de votre activité
3. **Choisir une technique** :
   - Pomodoro pour des sessions de travail structurées
   - Time Blocking pour la planification quotidienne
   - Eisenhower pour améliorer votre priorisation
   - Parkinson pour surmonter la procrastination

## 🏗️ Structure du projet

```
timelab_frontend/
├── src/
│   ├── components/              # Composants React réutilisables
│   │   ├── auth/               # Formulaires de connexion/inscription
│   │   ├── eisenhower/         # Composants de la Matrice
│   │   ├── Parkinson/          # Composants des défis
│   │   └── layout/             # Layouts et protection des routes
│   │
│   ├── pages/                  # Pages principales de l'application
│   │   ├── Dashboard.tsx       # Aperçu et statistiques
│   │   ├── Pomodoro.tsx        # Chronomètre Pomodoro
│   │   ├── TimeBlocking.tsx    # Planification par calendrier
│   │   ├── Eisenhower.tsx      # Entraînement de la Matrice
│   │   ├── ParkinsonHub.tsx    # Hub des défis Parkinson
│   │   ├── Login.tsx           # Page de connexion
│   │   └── Register.tsx        # Page d'inscription
│   │
│   ├── context/
│   │   └── AuthContext.tsx     # Gestion de l'état d'authentification
│   │
│   ├── hooks/
│   │   └── useParkinson.ts     # Hook personnalisé pour Parkinson
│   │
│   ├── services/
│   │   ├── api.ts              # Instance Axios et endpoints API
│   │   └── parkinsonService.ts # Appels API spécifiques à Parkinson
│   │
│   ├── data/
│   │   └── challengeTypes.ts   # Définitions des défis
│   │
│   ├── main.tsx                # Point d'entrée React
│   ├── App.tsx                 # Configuration du routage
│   └── index.css              # Styles globaux
│
├── index.html                  # Template HTML
├── vite.config.ts              # Configuration Vite
├── tailwind.config.ts          # Configuration Tailwind CSS
├── tsconfig.json               # Configuration TypeScript
└── package.json               # Dépendances et scripts
```

## 📝 Scripts disponibles

| Script | Description |
|--------|-------------|
| `npm run dev` | Démarre le serveur de développement |
| `npm run build` | Crée la build production |
| `npm run preview` | Aperçu de la build production en local |
| `npm run lint` | Vérifie la qualité du code avec ESLint |

## 🔌 Intégration API

L'application se connecte à un backend Laravel qui gère :

- **Authentification** - Inscription, connexion, JWT tokens
- **Gamification** - Gestion des points, niveaux, badges, leaderboard
- **Time Blocking** - Persistance des tâches planifiées
- **Défis Parkinson** - Validation des réponses et scoring

Voir `src/services/api.ts` pour tous les endpoints disponibles.

## 🎨 Personnalisation

### Thème et Couleurs

Modifiez `tailwind.config.ts` pour personnaliser :
- Palette de couleurs primaire
- Couleurs de fond et texte
- Espaces et shadows personnalisés

### Durée des sessions Pomodoro

Les durées sont configurables dans `src/pages/Pomodoro.tsx` :
```typescript
const SESSION_DURATION = 25 * 60; // 25 minutes
const SHORT_BREAK = 5 * 60;      // 5 minutes
const LONG_BREAK = 15 * 60;      // 15 minutes
```

## 🔐 Sécurité

- Les tokens JWT sont stockés localement dans localStorage
- Les requêtes API incluent automatiquement le token Bearer
- Les routes protégées redirigent vers la connexion si non authentifié
- TypeScript aide à prévenir les erreurs de types à la compilation

## 📱 Responsive Design

L'application est entièrement responsive et conçue avec une approche mobile-first utilisant Tailwind CSS.

## 🤝 Contribution

Les contributions sont bienvenues ! N'hésitez pas à :
1. Forker le projet
2. Créer une branche pour votre fonctionnalité
3. Commiter vos changements
4. Pousser vers la branche
5. Ouvrir une Pull Request

## 📄 Licence

Ce projet est sous licence [MIT](LICENSE).

## 📧 Support

Pour toute question ou problème, veuillez ouvrir une issue sur le repository GitHub.

---
