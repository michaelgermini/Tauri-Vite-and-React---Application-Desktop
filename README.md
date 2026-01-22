# 🚀 Tauri + Vite + React - Starter Kit Desktop

<div align="center">

![Capture d'écran](assets/localhost-tauri-vite-react.png)

**Application desktop moderne et performante**  
Combinant React 19, TypeScript, Vite et Tauri 2

[![Tauri](https://img.shields.io/badge/Tauri-2.0-24c8db?style=for-the-badge&logo=tauri)](https://tauri.app/)
[![React](https://img.shields.io/badge/React-19-61dafb?style=for-the-badge&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178c6?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-7.0-646cff?style=for-the-badge&logo=vite)](https://vite.dev/)
[![Rust](https://img.shields.io/badge/Rust-1.92-ce422b?style=for-the-badge&logo=rust)](https://www.rust-lang.org/)

[Installation](#-installation) • [Fonctionnalités](#-fonctionnalités) • [Documentation](#-guide-de-développement) • [Contribution](#-contribution)

</div>

---

## 📖 Table des Matières

- [À Propos](#-à-propos)
- [Technologies](#-technologies-utilisées)
- [Installation](#-installation)
- [Utilisation](#-utilisation)
- [Fonctionnalités](#-fonctionnalités)
- [Structure du Projet](#-structure-du-projet)
- [Guide de Développement](#-guide-de-développement)
- [Configuration IDE](#-configuration-ide)
- [Contribution](#-contribution)
- [Ressources](#-ressources-utiles)
- [Licence](#-licence)
- [Auteur](#-auteur)

---

## 🎯 À Propos

**Starter kit complet** pour créer des applications desktop multiplateformes avec Tauri, React et TypeScript. Ce template démontre la communication entre un frontend React moderne et un backend Rust performant via l'API Tauri IPC.

### ✨ Points Forts

- ⚡ **Performance native** grâce à Rust et Tauri
- 🎨 **Interface moderne** avec React 19 et animations fluides
- 🔒 **Sécurité** : isolation des contextes d'exécution
- 📦 **Léger** : binaires optimisés (< 5 MB)
- 🌗 **Mode sombre** automatique
- 🔄 **Hot Reload** pour un développement rapide

---

## 🚀 Technologies Utilisées

| Domaine | Technologie | Version | Description |
|---------|------------|---------|-------------|
| **Frontend** | React | 19.1.0 | Bibliothèque UI moderne |
| | TypeScript | 5.8.3 | Typage statique |
| | Vite | 7.0.4 | Build tool ultra-rapide |
| **Backend** | Rust | 1.92.0 | Langage système performant |
| | Tauri | 2.9.5 | Framework desktop |
| **Styling** | CSS | - | CSS personnalisé avec animations |

---

## 💾 Installation

### Prérequis

Assurez-vous d'avoir installé :

- **[Node.js](https://nodejs.org/)** ≥ 18.0
- **[Rust](https://rustup.rs/)** (dernière version stable)
- **[Visual Studio Build Tools](https://aka.ms/vs/17/release/vs_BuildTools.exe)** (Windows uniquement)

### Installation Rapide

```bash
# 1. Cloner le repository
git clone https://github.com/michaelgermini/Tauri-Vite-and-React---Application-Desktop.git

# 2. Naviguer dans le dossier
cd Tauri-Vite-and-React---Application-Desktop

# 3. Installer les dépendances
npm install

# 4. Lancer l'application
npm run tauri dev
```

> **⏱️ Première compilation** : 2-5 minutes (compilation Rust)  
> **Compilations suivantes** : < 30 secondes

### Scripts Disponibles

| Commande | Description |
|----------|-------------|
| `npm run dev` | Démarre uniquement Vite (frontend) |
| `npm run tauri dev` | Démarre l'application complète ⭐ |
| `npm run build` | Compile le frontend |
| `npm run tauri build` | Crée l'exécutable natif |
| `npm run preview` | Prévisualise le build |

---

## 🎮 Utilisation

### Démarrage

```bash
npm run tauri dev
```

**Ce qui se passe :**
1. ⚡ Vite démarre sur `http://localhost:1420`
2. 🦀 Rust compile le backend Tauri
3. 🖥️ Une fenêtre desktop s'ouvre automatiquement

### Fonctionnement de l'Application

#### 1️⃣ Système de Salutation

```
📝 Entrez un nom → "Alice"
🖱️ Cliquez sur "Greet"
💬 Résultat : "Hello, Alice! You've been greeted from Rust!"
```

**Ce processus démontre :**
- Communication React ↔️ Rust via Tauri IPC
- Validation frontend
- Traitement backend
- Affichage dynamique

#### 2️⃣ Logos Interactifs

| Logo | Couleur | Action |
|------|---------|--------|
| 🔷 **Vite** | Bleu | Ouvre la documentation Vite |
| 🔵 **Tauri** | Cyan | Ouvre la documentation Tauri |
| ⚛️ **React** | Bleu ciel | Ouvre la documentation React |

---

## 🎯 Fonctionnalités

### Interface Utilisateur

- ✅ Design moderne avec animations fluides
- ✅ Mode sombre automatique (`prefers-color-scheme`)
- ✅ Interface responsive et centrée
- ✅ Effets de glow colorés au survol

### Architecture

- ✅ Communication bidirectionnelle frontend/backend
- ✅ Backend Rust pour calculs intensifs
- ✅ Frontend React 19 réactif
- ✅ Plugins Tauri (opener pour liens externes)
- ✅ Hot Module Replacement (HMR)

### Sécurité & Performance

- 🔒 Isolation des contextes d'exécution
- ⚡ Compilation native optimisée
- 🚀 Démarrage rapide
- 💾 Binaires légers

---

## 📁 Structure du Projet

```
Tauri-Vite-and-React---Application-Desktop/
│
├── 📂 src/                          # Frontend React
│   ├── 📂 assets/
│   │   └── react.svg                # Logo React
│   ├── App.tsx                      # Composant principal
│   ├── App.css                      # Styles de l'app
│   ├── main.tsx                     # Point d'entrée React
│   └── vite-env.d.ts               # Types Vite
│
├── 📂 src-tauri/                    # Backend Rust + Tauri
│   ├── 📂 src/
│   │   ├── main.rs                  # Point d'entrée Rust
│   │   └── lib.rs                   # Commandes Tauri
│   ├── 📂 icons/                    # Icônes de l'app
│   │   ├── 32x32.png
│   │   ├── 128x128.png
│   │   ├── icon.png
│   │   └── ...                      # Autres formats
│   ├── 📂 capabilities/
│   │   └── default.json             # Permissions
│   ├── tauri.conf.json              # Configuration Tauri
│   ├── Cargo.toml                   # Dépendances Rust
│   └── build.rs                     # Script de build
│
├── 📂 public/                       # Assets publics
│   ├── tauri.svg
│   └── vite.svg
│
├── 📂 assets/                       # Documentation
│   └── localhost-tauri-vite-react.png
│
├── index.html                       # Point d'entrée HTML
├── package.json                     # Dépendances Node.js
├── vite.config.ts                   # Configuration Vite
├── tsconfig.json                    # Configuration TypeScript
└── README.md                        # Ce fichier
```

---

## 📝 Guide de Développement

### Modifier le Frontend (React/TypeScript)

1. **Éditez les composants** dans `src/`
2. **Les changements sont rechargés automatiquement** (HMR)

```typescript
// Exemple : src/App.tsx
import { invoke } from '@tauri-apps/api/core';

async function callBackend() {
  const result = await invoke('ma_commande', { param: 'valeur' });
  console.log(result);
}
```

### Ajouter une Commande Backend (Rust)

#### 1. Définir la fonction dans `src-tauri/src/lib.rs`

```rust
#[tauri::command]
fn ma_commande(param: &str) -> String {
    format!("Résultat depuis Rust: {}", param)
}
```

#### 2. Enregistrer la commande

```rust
#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .plugin(tauri_plugin_opener::init())
        .invoke_handler(tauri::generate_handler![
            greet,
            ma_commande  // ← Ajouter ici
        ])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

#### 3. Appeler depuis React

```typescript
import { invoke } from '@tauri-apps/api/core';

const result = await invoke('ma_commande', { param: 'test' });
```

### Configuration Tauri

Modifiez `src-tauri/tauri.conf.json` :

```json
{
  "productName": "Mon App",        // Nom de l'application
  "version": "1.0.0",               // Version
  "app": {
    "windows": [{
      "title": "Mon Application",   // Titre de la fenêtre
      "width": 1000,                // Largeur
      "height": 700                 // Hauteur
    }]
  }
}
```

### Personnaliser les Icônes

Remplacez les fichiers dans `src-tauri/icons/` :
- `32x32.png` - Icône petite taille
- `128x128.png` - Icône standard
- `icon.png` - Icône principale
- `icon.ico` - Format Windows
- `icon.icns` - Format macOS

---

## 🔧 Configuration IDE

### VS Code (Recommandé)

**Extensions essentielles :**

| Extension | Description |
|-----------|-------------|
| [Tauri](https://marketplace.visualstudio.com/items?itemName=tauri-apps.tauri-vscode) | Support Tauri officiel |
| [rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer) | Autocomplétion Rust |
| [ES7+ React Snippets](https://marketplace.visualstudio.com/items?itemName=dsznajder.es7-react-js-snippets) | Snippets React |
| [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) | Formatage automatique |
| [Error Lens](https://marketplace.visualstudio.com/items?itemName=usernamehw.errorlens) | Affichage inline des erreurs |

### Autres IDE

- **WebStorm** : Support intégré React + TypeScript
- **IntelliJ IDEA** : Avec plugins Rust et JavaScript

---

## 🤝 Contribution

Les contributions sont les bienvenues ! Voici comment participer :

### Comment Contribuer

1. **Fork** le projet
2. **Créer** une branche (`git checkout -b feature/AmazingFeature`)
3. **Commiter** vos changements (`git commit -m 'Add: Amazing Feature'`)
4. **Push** vers la branche (`git push origin feature/AmazingFeature`)
5. **Ouvrir** une Pull Request

### Types de Contributions

- 🐛 **Signaler des bugs** via les Issues
- 💡 **Proposer des fonctionnalités**
- 📝 **Améliorer la documentation**
- 🔧 **Soumettre des pull requests**
- ⭐ **Mettre une étoile** au projet

---

## 📚 Ressources Utiles

### Documentation Officielle

- [📘 Tauri Documentation](https://tauri.app/fr/) - Guide complet Tauri v2
- [⚛️ React Documentation](https://react.dev/) - Dernières fonctionnalités React 19
- [⚡ Vite Documentation](https://vite.dev/) - Guide Vite
- [🦀 The Rust Book](https://doc.rust-lang.org/book/) - Apprendre Rust

### Tutoriels Vidéo

- [Tauri 2.0 Tutorial](https://www.youtube.com/results?search_query=tauri+2.0+tutorial)
- [React 19 New Features](https://www.youtube.com/results?search_query=react+19+features)

### Communauté

- [Discord Tauri](https://discord.com/invite/tauri)
- [Reddit r/rust](https://www.reddit.com/r/rust/)
- [Reddit r/reactjs](https://www.reddit.com/r/reactjs/)

---

## 🎓 Valeur Pédagogique

Ce starter kit démontre les concepts fondamentaux du développement desktop moderne :

### Architecture Full-Stack

| Couche | Technologie | Rôle |
|--------|-------------|------|
| **Frontend** | React + TypeScript | Interface utilisateur réactive |
| **Backend** | Rust | Logique métier performante |
| **Communication** | Tauri IPC | Protocole sécurisé |

### Bonnes Pratiques

- ✅ **TypeScript** pour la sécurité des types
- ✅ **Modularité** : séparation frontend/backend
- ✅ **Performance** : compilation native
- ✅ **Sécurité** : isolation des contextes

### Technologies de Pointe

- 🚀 **React 19** - Dernières fonctionnalités
- 🦀 **Tauri 2** - Framework moderne
- ⚡ **Vite** - Build tool ultra-rapide
- 🔧 **Rust** - Langage système sûr

---

## 📄 Licence

Ce starter kit est basé sur le **template officiel Tauri**.  
Libre d'utilisation pour vos projets **personnels** et **commerciaux**.

```
MIT License - Libre d'utilisation
```

---

## 👤 Auteur

<div align="center">

**Michael Germini**

[![GitHub](https://img.shields.io/badge/GitHub-michaelgermini-181717?style=for-the-badge&logo=github)](https://github.com/michaelgermini)
[![Email](https://img.shields.io/badge/Email-michael@germini.info-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:michael@germini.info)

</div>

---

<div align="center">

### ⭐ Star ce projet si vous l'avez trouvé utile !

**[⬆ Retour en haut](#-tauri--vite--react---starter-kit-desktop)**

---

Made with ❤️ using [Tauri](https://tauri.app/), [React](https://react.dev/), and [Rust](https://www.rust-lang.org/)

</div>
