# Cadrage Studio — Recadrage photo par lot avec détection de visages

**Recadrez automatiquement des centaines de photos en local grâce à la détection de visages, sans aucun transfert vers un serveur externe.**

> Application web 100 % hors ligne : tout le traitement s'exécute dans votre navigateur. Aucune image n'est envoyée sur Internet.

[![Licence](https://img.shields.io/badge/Licence-GPLv3-blue.svg)](LICENSE)
[![Stack](https://img.shields.io/badge/Stack-HTML%2FJS-0B0B0D?logo=html5&logoColor=white)](index.html)

---

## 📖 Présentation du projet

**Cadrage Studio** est un studio de recadrage photo par lot conçu pour le recadrage précis de portraits. Il détecte automatiquement les visages dans vos photos et les recentre selon un cadrage optimisé, le tout directement dans votre navigateur, sans installation de logiciel et sans envoi de données vers un serveur externe.

### Pourquoi Cadrage Studio ?

- 🔒 **100 % local et privé** : vos photos ne quittent jamais votre machine.
- ⚡ **Par lot** : traitez plusieurs images à la fois en un seul clic.
- 🎯 **Détection de visages** : centrage automatique basé sur la détection faciale et les repères de points du visage (68 landmarks).
- 🖥️ **Aucune installation** : un navigateur moderne suffit.
- 📂 **Export simple** : récupérez vos photos recadrées directement depuis le navigateur.

---

## 🚀 Démarrage rapide

### Option 1 — Ouvrir directement (plus simple)

1. Clonez ou téléchargez ce dépôt :
   ```bash
   git clone https://github.com/cestpassicomplexe/cadrage-studio.git
   cd cadrage-studio
   ```
2. Ouvrez le fichier `index.html` dans votre navigateur (Chrome, Edge, Firefox, Safari…).

> ⚠️ Certains navigateurs bloquent le chargement des modules et des modèles depuis le protocole `file://`. Si l'application ne se charge pas ou reste blanche, utilisez l'Option 2 ci-dessous.

### Option 2 — Via un serveur local (recommandé)

Depuis la racine du projet, lancez par exemple :

**Avec Python 3 :**
```bash
python -m http.server 8000
```
Puis ouvrez `http://localhost:8000`.

**Avec Node.js (npx) :**
```bash
npx serve .
```
Puis ouvrez l'adresse indiquée (souvent `http://localhost:3000`).

---


## 🌐 Utilisation en ligne (GitHub Pages)

Ce projet est compatible **GitHub Pages** et peut être utilisé directement en ligne à l'adresse :

> **https://cestpassicomplexe.github.io/cadrage-studio/**

### Pour activer GitHub Pages sur ce dépôt :

1. Allez sur votre dépôt GitHub → **Settings** → **Pages** (dans la barre latérale).
2. Sous "Source", sélectionnez la branche **`main`** et le dossier **`/(root)`**.
3. Cliquez sur **Save**. GitHub va déployer le site automatiquement.
4. Une fois le déploiement terminé (quelques minutes), l'URL ci-dessus deviendra disponible.

> 💡 Astuce : Le site utilise des chemins d'importation relatifs, il est donc compatible avec le mode "Project Pages" (`/user/repo`) sans configuration supplémentaire.

### Option — Cloner et tester en local avant de déployer :

Vous pouvez tester le déploiement en local en utilisant un serveur :

```bash
# Avec Python 3
python -m http.server 8000
```
Ouvrez ensuite `http://localhost:8000` pour vérifier que tout fonctionne correctement avant de pousser sur GitHub.

```bash
# Avec Node.js (npx)
npx serve .
```
Ouvrez l'adresse indiquée (souvent `http://localhost:3000`).

## 📋 Mode d'emploi

1. **Importez vos photos**  
   Sélectionnez une ou plusieurs images (JPEG, PNG, etc.) depuis l'interface de l'application.

2. **Lancez l'analyse**  
   Cliquez sur le bouton de détection/recadrage. Cadrage Studio localise automatiquement les visages présents dans chaque photo.

3. **Ajustez le cadrage**  
   Vérifiez le centrage sur chaque portrait et affinez le recadrage si nécessaire grâce aux outils d'ajustement proposés.

4. **Exportez le résultat**  
   Téléchargez les photos recadrées individuellement ou par lot sur votre ordinateur.

> Toutes les étapes se déroulent en local : aucune donnée n'est transmise à un serveur tiers.

---

## 🛠️ Technologies utilisées

- **HTML5 / JavaScript (ES Modules)** — application front-end vanilla, sans framework.
- **Détection faciale** — modèles de détection de visages et repères faciaux (68 landmarks) stockés dans le dossier `models/` :
  - `tiny_face_detector_model`
  - `ssd_mobilenetv1_model`
  - `face_landmark_68_tiny_model`
- **CSS** — styles embarqués dans `assets/`.
- **Images de démo** — disponibles dans `src/assets/images/` et `assets/`.

---

## 🗂️ Structure du dépôt

```
cadrage-studio/
├── index.html          # Point d'entrée de l'application
├── LICENSE             # Licence GNU GPL v3
├── README.md           # Ce fichier
├── assets/             # Bundle JS/CSS généré et ressources statiques
│   ├── index-*.js
│   ├── index-*.css
│   ├── aistudio/
│   └── *.jpg           # Exemples de rendus
├── models/             # Modèles de détection faciale (face-api.js)
│   ├── tiny_face_detector_model*
│   ├── ssd_mobilenetv1_model*
│   └── face_landmark_68_tiny_model*
└── src/
    └── assets/images/  # Photos de démonstration
```

---

## 📜 Licence

Ce projet est distribué sous licence **GNU General Public License v3.0**. Consultez le fichier [LICENSE](LICENSE) pour plus de détails.

---

## 🙏 Remerciements

Conçu avec ❤️ pour le recadrage de portraits en toute confidentialité.

Fait avec [c'est pas si complexe](https://github.com/cestpassicomplexe).