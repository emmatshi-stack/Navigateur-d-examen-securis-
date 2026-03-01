# TELUQ Lockdown Browser - Site Web

Ce dossier contient le site web statique pour la présentation de la solution TELUQ Lockdown Browser.

## 🌐 Accès au Site

Le site est hébergé sur GitHub Pages à l'adresse:
**https://emmatshi-stack.github.io/Navigateur-S-curis-/**

## 📁 Structure

```
docs/
├── index.html          # Page principale du blogpost
├── _config.yml         # Configuration Jekyll pour GitHub Pages
└── README.md          # Ce fichier
```

## 🚀 Déploiement sur GitHub Pages

### Étapes à suivre:

1. **Activer GitHub Pages dans votre repository**
   - Allez sur votre repository GitHub
   - Cliquez sur **Settings** (Paramètres)
   - Dans le menu latéral, cliquez sur **Pages**
   - Sous **Source**, sélectionnez:
     - Branch: `main`
     - Folder: `/docs`
   - Cliquez sur **Save**

2. **Attendre le déploiement**
   - GitHub va automatiquement déployer votre site
   - Cela prend généralement 1-2 minutes
   - Vous verrez un message vert avec l'URL de votre site

3. **Accéder au site**
   - L'URL sera: `https://emmatshi-stack.github.io/Navigateur-S-curis-/`
   - Cliquez sur le lien pour voir votre blogpost en ligne

## 🎨 Personnalisation

Pour modifier le contenu du blogpost:

1. Éditez le fichier `index.html`
2. Commit et push les changements:
   ```bash
   git add docs/index.html
   git commit -m "Update blogpost"
   git push origin main
   ```
3. GitHub Pages mettra à jour automatiquement le site

## 📝 Contenu du Blogpost

Le blogpost présente:

- ✨ Fonctionnalités principales
- 🏗️ Architecture du système
- 🔐 Fonctionnalités de sécurité
- ⚙️ Stack technologique
- 🚀 Guide d'installation

## 🖼️ Ajout d'Images

Pour ajouter des images/screenshots:

1. Créez un dossier `docs/images/`
2. Ajoutez vos images dans ce dossier
3. Référencez-les dans `index.html`:
   ```html
   <img src="images/screenshot.png" alt="Description">
   ```

## 📱 Responsive

Le site est complètement responsive et s'adapte aux:
- 📱 Mobiles
- 💻 Tablettes
- 🖥️ Ordinateurs de bureau

## 🎨 Design

- Police: Inter (Google Fonts)
- Icônes: Font Awesome 6.4
- Couleurs: Thème TELUQ (bleu et violet)
- Animations: CSS3 avec transitions fluides

## 📄 Licence

CC0-1.0
