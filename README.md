# 🚀 Next.js + shadcn/ui Boilerplate

Un boilerplate moderne et complet pour démarrer rapidement vos projets Next.js avec shadcn/ui, TypeScript et Tailwind CSS.

## ✨ Fonctionnalités

- ⚡ **Next.js 14** avec App Router
- 🎨 **shadcn/ui** - Composants UI modernes et accessibles
- 🎯 **TypeScript** - Typage statique complet
- 💅 **Tailwind CSS** - Framework CSS utilitaire
- 🌙 **Mode sombre** - Support natif avec next-themes
- 📱 **Responsive** - Design adaptatif mobile-first
- 🐳 **Docker** - Configuration complète pour développement et production
- 🔧 **ESLint & Prettier** - Qualité de code et formatage
- 📦 **Composants prêts** - Badge, Button, Card, Dialog, etc.

## 🛠️ Technologies utilisées

- **Framework**: Next.js 14.2.5
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS 4.1.12
- **UI Components**: shadcn/ui + Radix UI
- **Icons**: Lucide React + Tabler Icons
- **Theme**: next-themes
- **Containerization**: Docker + Docker Compose

## 🚀 Démarrage rapide

### Prérequis

- Node.js 18+ 
- npm 8+
- Docker (optionnel)

### Installation

```bash
# Cloner le repository
git clone <votre-repo>
cd boilerplate-nextjs-shadcn

# Installer les dépendances
npm install

# Démarrer en développement
npm run dev
```

L'application sera disponible sur [http://localhost:3001](http://localhost:3001)

## 🐳 Docker

### Production

```bash
# Build et démarrage
docker-compose up --build

# Ou avec les scripts npm
npm run docker:compose
```

### Développement

```bash
# Mode développement avec hot reload
docker-compose --profile dev up --build
```

## 📜 Scripts disponibles

```bash
# Développement
npm run dev          # Serveur de développement (port 3001)
npm run build        # Build de production
npm run start        # Serveur de production (port 3001)

# Qualité de code
npm run lint         # Vérification ESLint
npm run type-check   # Vérification TypeScript
npm run format       # Formatage Prettier
npm run format:check # Vérification formatage

# Docker
npm run docker:build      # Build image Docker
npm run docker:run        # Run container Docker
npm run docker:compose    # Docker Compose up
npm run docker:compose:down # Docker Compose down

# Maintenance
npm run clean        # Nettoyer les dossiers build
npm run reinstall   # Réinstaller complètement
```

## 📁 Structure du projet

```
src/
├── app/                 # App Router Next.js
│   ├── globals.css     # Styles globaux
│   ├── layout.tsx      # Layout principal
│   └── page.tsx        # Page d'accueil
├── components/         # Composants réutilisables
│   └── ui/            # Composants shadcn/ui
│       ├── button.tsx
│       ├── card.tsx
│       ├── dialog.tsx
│       └── ...
├── hooks/             # Hooks personnalisés
│   └── use-mobile.ts
└── lib/               # Utilitaires
    └── utils.ts       # Fonctions utilitaires
```

## 🎨 Composants UI disponibles

- **Badge** - Étiquettes et badges
- **Button** - Boutons avec variantes
- **Card** - Cartes et conteneurs
- **Dialog** - Modales et dialogues
- **Dropdown Menu** - Menus déroulants
- **Input** - Champs de saisie
- **Label** - Étiquettes de formulaire
- **Separator** - Séparateurs visuels
- **Tabs** - Onglets
- **Textarea** - Zones de texte
- **Theme Toggle** - Basculeur de thème
- **Tooltip** - Info-bulles

## 🌙 Thème et personnalisation

Le boilerplate inclut un système de thème complet :

- Mode clair/sombre automatique
- Persistance des préférences utilisateur
- Variables CSS personnalisables
- Support des couleurs système

## 🔧 Configuration

### Tailwind CSS

Configuration dans `tailwind.config.js` avec :
- Support des couleurs shadcn/ui
- Animations personnalisées
- Breakpoints responsive

### TypeScript

Configuration stricte dans `tsconfig.json` :
- Vérifications strictes activées
- Path mapping configuré
- Support des imports absolus

## 📦 Ajout de nouveaux composants

```bash
# Ajouter un composant shadcn/ui
npx shadcn@latest add [component-name]

# Exemple
npx shadcn@latest add alert
npx shadcn@latest add table
```

## 🚀 Déploiement

### Vercel (recommandé)

```bash
# Déploiement automatique avec Vercel
vercel --prod
```

### Docker

```bash
# Build pour production
docker build -t votre-app .

# Run en production
docker run -p 3001:3000 votre-app
```



