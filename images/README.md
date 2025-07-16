# 📊 Exemple de placeholder pour dossier images

Ce dossier contient tous les placeholders pour les images utilisées dans le wiki.

## 📁 Structure des Images

### 🏗️ Architecture
- `architecture-overview.png` - Vue d'ensemble de l'architecture
- `backend-diagram.png` - Diagramme du backend
- `frontend-diagram.png` - Diagramme du frontend
- `sequence-diagram.png` - Diagramme de séquence
- `database-schema.png` - Schéma de base de données
- `deployment-diagram.png` - Diagramme de déploiement
- `monitoring-dashboard.png` - Dashboard de monitoring

### 🎨 Interface Utilisateur
- `user-interface.png` - Interface principale
- `login-screen.png` - Écran de connexion
- `main-interface-annotated.png` - Interface avec annotations
- `new-conversation.gif` - Animation nouvelle conversation
- `document-search.png` - Interface de recherche
- `conversation-history.png` - Historique des conversations
- `bookmarks.png` - Gestion des favoris
- `user-settings.png` - Paramètres utilisateur
- `mobile-interface.png` - Interface mobile
- `advanced-search.png` - Recherche avancée
- `user-stats.png` - Statistiques utilisateur

### ⚙️ Configuration
- `configuration-overview.png` - Vue d'ensemble configuration
- `database-schema-detailed.png` - Schéma BDD détaillé
- `performance-monitoring.png` - Monitoring performance

### 🚀 Installation
- `prerequisites-check.png` - Vérification prérequis
- `project-structure.png` - Structure du projet
- `docker-compose-setup.png` - Configuration Docker
- `backend-setup.png` - Configuration backend
- `frontend-setup.png` - Configuration frontend
- `health-check.png` - Vérification santé
- `first-launch-interface.png` - Interface premier lancement
- `admin-login.png` - Connexion admin
- `initial-settings.png` - Paramètres initiaux
- `initial-metrics.png` - Métriques initiales

### 🔧 Dépannage
- `port-error-solution.png` - Solution erreur port
- `database-error-fix.png` - Correction erreur BDD
- `openai-error-fix.png` - Correction erreur OpenAI
- `performance-monitoring.png` - Monitoring performance

### 📞 Support
- `contact-options.png` - Options de contact
- `team-lead.png` - Chef de projet
- `polytech-campus.png` - Campus Polytech
- `user-training.png` - Formation utilisateur
- `discord-server.png` - Serveur Discord
- `bug-report-form.png` - Formulaire bug
- `badges-system.png` - Système badges

### 💡 Fonctionnalités
- `openai-key-setup.png` - Configuration clé OpenAI
- `language-settings.png` - Paramètres langue
- `document-upload.png` - Upload document
- `theme-selection.png` - Sélection thème
- `analytics-dashboard.png` - Dashboard analytics

## 🎨 Spécifications Techniques

### Formats Supportés
- **PNG** : Images avec transparence
- **JPG** : Photos et captures d'écran
- **GIF** : Animations courtes
- **SVG** : Icônes et diagrammes vectoriels

### Dimensions Recommandées
- **Screenshots** : 1920x1080 ou 1280x720
- **Diagrammes** : 1200x800
- **Icônes** : 64x64, 128x128, 256x256
- **Mobile** : 390x844 (iPhone) ou 412x915 (Android)

### Optimisation
- **Compression** : Optimisées pour le web
- **Poids** : < 500KB par image
- **Qualité** : 85% pour JPG, PNG-8 si possible

## 🔄 Génération Automatique

### Script de Génération
```bash
#!/bin/bash
# Génération automatique des placeholders

IMAGES_DIR="images"
mkdir -p $IMAGES_DIR

# Couleurs Polytech
PRIMARY_COLOR="#1e3a8a"
SECONDARY_COLOR="#60a5fa"
ACCENT_COLOR="#f59e0b"

# Architecture
convert -size 1200x800 xc:$PRIMARY_COLOR \
  -fill white -pointsize 48 -gravity center \
  -annotate +0+0 "Architecture Overview\nPlaceholder" \
  $IMAGES_DIR/architecture-overview.png

# Interface
convert -size 1920x1080 xc:$SECONDARY_COLOR \
  -fill white -pointsize 36 -gravity center \
  -annotate +0+0 "User Interface\nPlaceholder" \
  $IMAGES_DIR/user-interface.png

# Continue pour toutes les images...
```

### Outils Recommandés
- **Figma** : Design des interfaces
- **Lucidchart** : Diagrammes techniques
- **Canva** : Infographies et présentations
- **Snagit** : Captures d'écran annotées

## 📝 Conventions de Nommage

### Format
`{section}-{type}-{description}.{extension}`

### Exemples
- `architecture-diagram-overview.png`
- `ui-screenshot-login.png`
- `setup-animation-docker.gif`
- `error-solution-database.png`

### Préfixes par Section
- `arch-` : Architecture
- `ui-` : Interface utilisateur
- `setup-` : Installation
- `config-` : Configuration
- `error-` : Dépannage
- `support-` : Support
- `feature-` : Fonctionnalités

## 🎯 Création des Images

### Captures d'Écran
1. **Résolution native** : Éviter le redimensionnement
2. **Annotations** : Flèches, callouts, surligneur
3. **Cohérence** : Même style d'annotation
4. **Contexte** : Inclure assez de contexte

### Diagrammes
1. **Clarté** : Lisible à 100% et 50%
2. **Légendes** : Explicites et complètes
3. **Couleurs** : Palette Polytech
4. **Formats** : SVG pour vectoriel, PNG pour bitmap

### Animations
1. **Durée** : 2-5 secondes maximum
2. **Poids** : < 1MB si possible
3. **Boucle** : Infinie ou non selon contexte
4. **Fluidité** : 30 FPS minimum

## 🔧 Maintenance des Images

### Contrôle Qualité
- **Vérification** : Toutes les images sont référencées
- **Cohérence** : Style uniforme
- **Optimisation** : Compression appropriée
- **Accessibilité** : Alt text dans le markdown

### Mise à Jour
- **Versioning** : Garder les anciennes versions
- **Changelog** : Documenter les changements
- **Review** : Validation par l'équipe
- **Deploy** : Synchronisation avec le wiki

---

*Ce dossier sera rempli avec les vraies images lors de la finalisation du wiki.*
