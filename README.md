# Tauri, Vite, and React - Application Desktop

Une application desktop moderne construite avec Tauri, React et TypeScript. Cette application combine la puissance de Rust pour le backend avec la flexibilité de React pour l'interface utilisateur.

## 🚀 Technologies Utilisées

- **Frontend**: React 19 + TypeScript + Vite
- **Backend**: Rust + Tauri 2
- **Styling**: Tailwind CSS
- **Build Tool**: Vite

## 📁 Structure du Projet

```
mini-bexio/
├── src/                    # Code source React/TypeScript
│   ├── assets/            # Assets statiques
│   │   └── react.svg      # Logo React
│   ├── App.tsx            # Composant principal
│   └── main.tsx           # Point d'entrée React
├── src-tauri/             # Code source Rust/Tauri
│   ├── src/
│   │   ├── main.rs        # Point d'entrée Rust
│   │   └── lib.rs         # Logique principale
│   ├── icons/             # Icônes de l'application
│   │   ├── 32x32.png      # Icône 32x32
│   │   ├── 128x128.png    # Icône 128x128
│   │   ├── icon.png       # Icône principale
│   │   └── ...            # Autres icônes (Square*, StoreLogo, etc.)
│   └── tauri.conf.json    # Configuration Tauri
├── package.json           # Dépendances Node.js
└── vite.config.ts         # Configuration Vite
```

## 🖼️ Assets Disponibles

### Capture d'écran de l'application
![Capture d'écran Tauri, Vite, and React](assets/localhost-tauri-vite-react.png)

### Icônes PNG
Toutes les icônes de l'application sont localisées dans `src-tauri/icons/` et incluent :
- Icônes de différentes tailles pour Windows (32x32, 128x128, etc.)
- Icônes carrées pour le Microsoft Store
- Icône principale et icône haute résolution

### Assets SVG
- **`react.svg`** - Logo React officiel (localisé dans `src/assets/`)

### Utilisation des Assets

#### Dans le code React :
```typescript
// Importer un asset SVG
import reactLogo from './assets/react.svg';

// Utiliser dans un composant
<img src={reactLogo} alt="React Logo" />
```

#### Configuration des icônes Tauri :
Les icônes PNG sont automatiquement utilisées par Tauri selon la configuration dans `tauri.conf.json` pour :
- L'icône de la barre des tâches
- L'icône du programme dans l'explorateur
- Les icônes d'installation
- Les icônes du Microsoft Store

## 🛠️ Installation et Développement

### Prérequis
- [Node.js](https://nodejs.org/) (version 18+)
- [Rust](https://rustup.rs/)
- [Visual Studio Build Tools](https://aka.ms/vs/17/release/vs_BuildTools.exe) (Windows)

### Installation
```bash
# Installer les dépendances Node.js
npm install

# Installer les dépendances Rust (automatique avec Tauri)
npm run tauri dev
```

### Scripts Disponibles
```bash
# Développement
npm run dev          # Démarre le serveur Vite
npm run tauri dev    # Démarre l'application Tauri en mode dev

# Build
npm run build        # Build l'application pour la production
npm run tauri build  # Build l'application Tauri

# Aperçu
npm run preview      # Aperçu de l'application buildée
```

## 🎯 Fonctionnalités

### Interface Utilisateur
- **Design moderne** avec Tailwind CSS et animations fluides
- **Support du mode sombre** automatique selon les préférences système
- **Interface responsive** centrée et élégante
- **Effets visuels** : animations au survol des logos et boutons

### Logos Interactifs
- **Logo Vite** : Ouvre la documentation Vite (bleu avec effet glow)
- **Logo Tauri** : Ouvre la documentation Tauri (cyan avec effet glow)
- **Logo React** : Ouvre la documentation React (bleu ciel avec effet glow)

### Fonctionnalité Principale : Greeting System
- **Champ de saisie** pour entrer un nom d'utilisateur
- **Bouton "Greet"** avec design moderne et effets de survol
- **Communication temps réel** entre React (frontend) et Rust (backend)
- **Message personnalisé** généré par le backend Rust

### Architecture Technique
- **Communication bidirectionnelle** frontend/backend via Tauri IPC
- **Backend performant** en Rust pour les calculs intensifs
- **Frontend réactif** avec React 19 et TypeScript
- **Plugins Tauri** intégrés (opener pour ouvrir les liens externes)

## 🎮 Comment Utiliser l'Application

### Démarrage Rapide
1. **Lancez l'application** : `npm run tauri dev`
2. **Entrez votre nom** dans le champ de saisie
3. **Cliquez sur "Greet"** pour voir la magie opérer !
4. **Explorez les logos** : Cliquez dessus pour découvrir les technologies

### Fonctionnalités Interactives

#### Le Système de Salutation
```
1. Tapez votre nom : "Alice"
2. Cliquez sur "Greet"
3. Résultat : "Hello, Alice! You've been greeted from Rust!"
```

Ce processus démontre :
- **Validation de formulaire** côté frontend
- **Communication sécurisée** vers le backend Rust
- **Traitement côté serveur** et retour de réponse
- **Affichage dynamique** du résultat

#### Navigation par Logos
- **🔷 Vite** : Découvrez l'outil de build ultra-rapide
- **🔵 Tauri** : Explorez le framework pour applications desktop
- **⚛️ React** : Plongez dans la bibliothèque UI moderne

### Expérience Utilisateur
- **Interface intuitive** avec retour visuel immédiat
- **Animations fluides** pour une expérience moderne
- **Accessibilité** : support clavier et design responsive
- **Performance** : compilation Rust pour des réponses instantanées

## 🏃‍♂️ Exécution

Pour lancer l'application en mode développement :

```bash
npm run tauri dev
```

Cela va :
1. Démarrer le serveur de développement Vite
2. Compiler le code Rust
3. Ouvrir une fenêtre d'application desktop

## 📝 Développement

### Ajouter de nouvelles fonctionnalités
- **Frontend**: Modifier les fichiers dans `src/`
- **Backend**: Modifier les fichiers dans `src-tauri/src/`
- **Configuration**: Modifier `src-tauri/tauri.conf.json`

### API Tauri
Pour communiquer entre React et Rust :
```typescript
import { invoke } from '@tauri-apps/api/core';

// Appeler une fonction Rust depuis React
const result = await invoke('my_function', { param: 'value' });
```

## 🔧 Configuration IDE Recommandée

- [VS Code](https://code.visualstudio.com/) + [Tauri](https://marketplace.visualstudio.com/items?itemName=tauri-apps.tauri-vscode) + [rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer)

## 📦 À propos

Ce projet est un **starter kit** pour créer des applications desktop avec Tauri, React et TypeScript. Il fournit une base solide pour développer des applications natives multiplateformes avec une interface moderne en React et un backend performant en Rust.

### ✨ Caractéristiques du starter kit
- Configuration prête à l'emploi de Tauri v2
- Interface React moderne avec TypeScript
- Système d'icônes complet pour tous les formats
- Communication frontend/backend configurée
- Structure de projet organisée et documentée

### 🎓 Valeur Pédagogique

Cette application démontre parfaitement les concepts fondamentaux du développement d'applications desktop modernes :

#### Architecture Full-Stack
- **Frontend** : Interface utilisateur réactive avec React
- **Backend** : Logique métier performante avec Rust
- **Communication** : Protocole IPC sécurisé via Tauri

#### Bonnes Pratiques
- **TypeScript** pour la sécurité des types
- **Modularité** : séparation claire frontend/backend
- **Performance** : compilation native pour des vitesses optimales
- **Sécurité** : isolation des contextes d'exécution

#### Technologies de Pointe
- **React 19** : dernières fonctionnalités de React
- **Tauri 2** : framework moderne pour applications natives
- **Vite** : bundler ultra-rapide pour le développement
- **Rust** : langage système sûr et performant

## 📄 Licence

Ce starter kit est basé sur le template Tauri officiel.
