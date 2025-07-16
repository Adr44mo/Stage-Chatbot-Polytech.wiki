# 📦 Guide d'Installation

## 🎯 Vue d'ensemble

![Installation Overview](images/installation-overview.png)
*Vue d'ensemble du processus d'installation*

Ce guide vous accompagne dans l'installation complète du chatbot RAG Polytech Sorbonne.

## 🔧 Prérequis

### Logiciels Requis

| Composant | Version Minimale | Version Recommandée | Installation |
|-----------|------------------|---------------------|--------------|
| **Python** | 3.10 | 3.12+ | [python.org](https://python.org) |
| **Node.js** | 16 | 18+ | [nodejs.org](https://nodejs.org) |
| **Docker** | 20.10 | 24+ | [docker.com](https://docker.com) |
| **Git** | 2.30 | 2.40+ | [git-scm.com](https://git-scm.com) |

![Prerequisites](images/prerequisites-diagram.png)
*Diagramme des prérequis*

### Vérification des Prérequis

```bash
# Vérification des versions
python --version  # Python 3.12.x
node --version    # v18.x.x
npm --version     # 9.x.x
docker --version  # Docker version 24.x.x
git --version     # git version 2.40.x

# Vérification des permissions Docker
docker ps
```

### Configuration Système

#### Ressources Minimales
- **RAM** : 4 GB (8 GB recommandé)
- **Stockage** : 10 GB libre
- **CPU** : 2 cores (4 cores recommandé)
- **Réseau** : Connexion internet stable

#### Ports Requis
- **3000** : Frontend React
- **8000** : Backend FastAPI
- **5432** : PostgreSQL
- **6379** : Redis
- **8001** : Chroma DB

## 🚀 Installation Rapide

### Option 1 : Docker Compose (Recommandé)

```bash
# 1. Cloner le projet
git clone https://github.com/Adr44mo/Stage-Chatbot-Polytech.git
cd Stage-Chatbot-Polytech

# 2. Configuration
cp .env.example .env
# Éditez .env avec vos valeurs (voir section Configuration)

# 3. Démarrage
docker-compose up -d

# 4. Vérification
docker-compose ps
```

![Docker Setup](images/docker-setup.png)
*Configuration Docker Compose*

### Option 2 : Installation Manuelle

```bash
# 1. Cloner le projet
git clone https://github.com/Adr44mo/Stage-Chatbot-Polytech.git
cd Stage-Chatbot-Polytech

# 2. Backend
cd Fastapi/backend
python -m venv venv
source venv/bin/activate  # Linux/Mac
# ou venv\Scripts\activate  # Windows
pip install -r requirements.txt

# 3. Frontend
cd ../frontend
npm install

# 4. Base de données (PostgreSQL requis)
createdb polytech_chatbot
python -m alembic upgrade head

# 5. Démarrage
# Terminal 1 - Backend
cd Fastapi/backend
source venv/bin/activate
uvicorn main:app --reload --host 0.0.0.0 --port 8000

# Terminal 2 - Frontend
cd Fastapi/frontend
npm start
```

## ⚙️ Configuration Détaillée

### Variables d'Environnement

**Fichier `.env`** à la racine du projet :

```env
# ===================
# Configuration API
# ===================
API_HOST=localhost
API_PORT=8000
API_DEBUG=true
API_VERSION=v1

# ===================
# Base de Données
# ===================
DATABASE_URL=postgresql://postgres:password@localhost:5432/polytech_chatbot
DATABASE_POOL_SIZE=10
DATABASE_MAX_OVERFLOW=20

# ===================
# OpenAI Configuration
# ===================
OPENAI_API_KEY=sk-your-openai-key-here
MODEL_NAME=gpt-4
MODEL_TEMPERATURE=0.7
MAX_TOKENS=2000

# ===================
# Base Vectorielle
# ===================
VECTOR_DB_TYPE=chroma
VECTOR_DB_URL=http://localhost:8001
VECTOR_DB_COLLECTION=polytech_docs

# ===================
# Sécurité
# ===================
SECRET_KEY=your-super-secret-key-change-this-in-production
JWT_ALGORITHM=HS256
JWT_EXPIRE_MINUTES=30

# ===================
# Redis Cache
# ===================
REDIS_URL=redis://localhost:6379
REDIS_DB=0
CACHE_TTL=3600

# ===================
# Configuration Frontend
# ===================
REACT_APP_API_URL=http://localhost:8000
REACT_APP_WEBSOCKET_URL=ws://localhost:8000/ws
```

![Environment Config](images/environment-config.png)
*Configuration des variables d'environnement*

### Obtention des Clés API

#### OpenAI API Key
1. Créez un compte sur [platform.openai.com](https://platform.openai.com)
2. Naviguez vers "API Keys" dans le menu
3. Créez une nouvelle clé secrète
4. Copiez la clé dans votre fichier `.env`

⚠️ **Important** : Gardez votre clé secrète et ne la partagez jamais !

#### Autres Services (Optionnel)
- **Pinecone** : Pour base vectorielle alternative
- **Mistral AI** : Pour LLM alternatif
- **Anthropic** : Pour Claude API

## 🎛️ Scripts d'Installation

### Script d'Installation Automatique

**Fichier `install.sh` :**

```bash
#!/bin/bash

set -e  # Arrêt en cas d'erreur

echo "🚀 Installation du Chatbot Polytech Sorbonne"
echo "============================================"

# Vérification des prérequis
echo "📋 Vérification des prérequis..."
command -v python3 >/dev/null 2>&1 || { echo "Python 3 requis"; exit 1; }
command -v node >/dev/null 2>&1 || { echo "Node.js requis"; exit 1; }
command -v docker >/dev/null 2>&1 || { echo "Docker requis"; exit 1; }
command -v git >/dev/null 2>&1 || { echo "Git requis"; exit 1; }

# Clonage du projet
echo "📥 Clonage du projet..."
if [ ! -d "Stage-Chatbot-Polytech" ]; then
    git clone https://github.com/Adr44mo/Stage-Chatbot-Polytech.git
fi
cd Stage-Chatbot-Polytech

# Configuration
echo "⚙️ Configuration..."
if [ ! -f ".env" ]; then
    cp .env.example .env
    echo "⚠️ Veuillez configurer le fichier .env avec vos valeurs"
    echo "En particulier : OPENAI_API_KEY, SECRET_KEY, DATABASE_URL"
    read -p "Appuyez sur Entrée après avoir configuré .env..."
fi

# Création des dossiers
echo "📁 Création des dossiers..."
mkdir -p {logs,uploads,data/chroma,backups}

# Installation avec Docker
echo "🐳 Installation avec Docker..."
docker-compose up -d --build

# Attente des services
echo "⏳ Attente du démarrage des services..."
sleep 30

# Vérification
echo "🔍 Vérification de l'installation..."
if curl -s http://localhost:8000/health | grep -q "healthy"; then
    echo "✅ Backend opérationnel"
else
    echo "❌ Problème avec le backend"
    exit 1
fi

if curl -s http://localhost:3000 | grep -q "html"; then
    echo "✅ Frontend opérationnel"
else
    echo "❌ Problème avec le frontend"
    exit 1
fi

# Création de l'utilisateur admin
echo "👤 Création de l'utilisateur admin..."
python scripts/create_admin.py

# Chargement des données initiales
echo "📚 Chargement des données initiales..."
if [ -d "data/sample_documents" ]; then
    python scripts/load_sample_data.py
fi

echo "🎉 Installation terminée avec succès !"
echo ""
echo "🌐 Accès au système :"
echo "  - Frontend : http://localhost:3000"
echo "  - Backend : http://localhost:8000"
echo "  - Documentation : http://localhost:8000/docs"
echo "  - Monitoring : http://localhost:3001"
echo ""
echo "👤 Connexion admin :"
echo "  - Username : admin"
echo "  - Password : admin123"
echo ""
echo "⚠️ N'oubliez pas de changer le mot de passe admin !"
```

### Script d'Installation Rapide

```bash
# Installation en une commande
chmod +x install.sh
./install.sh
```

## 🔧 Dépannage Installation

### Problèmes Courants

#### 1. Docker non démarré
```bash
sudo systemctl start docker
sudo systemctl enable docker
```

#### 2. Ports occupés
```bash
# Trouver le processus
sudo netstat -tulpn | grep :8000
# Arrêter le processus
sudo kill -9 PID
```

#### 3. Permissions Docker
```bash
sudo usermod -aG docker $USER
# Redémarrer la session
```

#### 4. Problème de build
```bash
# Nettoyer et reconstruire
docker-compose down
docker system prune -a
docker-compose up -d --build --force-recreate
```

### Logs de Débogage

```bash
# Logs généraux
docker-compose logs -f

# Logs d'un service spécifique
docker-compose logs -f api

# Logs en temps réel
docker-compose logs -f --tail=100
```

## 📈 Validation de l'Installation

### Checklist Finale

- [ ] **Services Docker** : Tous en état "Up"
- [ ] **Ports** : 3000, 8000, 5432, 6379, 8001 ouverts
- [ ] **API Health** : http://localhost:8000/health retourne "healthy"
- [ ] **Frontend** : http://localhost:3000 accessible
- [ ] **Documentation** : http://localhost:8000/docs accessible
- [ ] **Base de données** : Connexion OK
- [ ] **Redis** : Connexion OK
- [ ] **Chroma** : Connexion OK
- [ ] **Utilisateur admin** : Créé et fonctionnel
- [ ] **Test de chat** : Première question fonctionne

### Tests Fonctionnels

```bash
# Test d'authentification
curl -X POST http://localhost:8000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "admin123"}'

# Test de chat (avec token)
curl -X POST http://localhost:8000/api/chat \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{"message": "Bonjour, pouvez-vous me présenter Polytech ?"}'
```

## 🚀 Prochaines Étapes

Après une installation réussie :

1. **[Premier Lancement](Premier-Lancement)** - Guide de démarrage
2. **[Configuration](Configuration)** - Personnalisation avancée
3. **[Guide Utilisateur](Guide-Utilisateur)** - Utilisation du système
4. **[Architecture](Architecture)** - Compréhension technique

---

*En cas de problème, consultez le [Troubleshooting](Troubleshooting) ou contactez le [Support](Contact).*
