# 🚀 Premier Lancement

## 📋 Pré-requis

Avant de démarrer le système, assurez-vous que les éléments suivants sont en place :

![Prerequisites Check](images/prerequisites-check.png)
*Vérification des prérequis système*

### Logiciels Requis

| Composant | Version | Installation |
|-----------|---------|--------------|
| **Python** | 3.12+ | [python.org](https://python.org) |
| **Node.js** | 18+ | [nodejs.org](https://nodejs.org) |
| **Docker** | 24+ | [docker.com](https://docker.com) |
| **Git** | 2.40+ | [git-scm.com](https://git-scm.com) |

### Vérification des Prérequis

```bash
# Vérification des versions
python --version
node --version
docker --version
git --version

# Vérification des permissions
docker ps
```

## 🔧 Configuration Initiale

### 1. Clonage du Repository

```bash
# Clone du projet principal
git clone https://github.com/Adr44mo/Stage-Chatbot-Polytech.git
cd Stage-Chatbot-Polytech

# Vérification de la structure
ls -la
```

![Project Structure](images/project-structure.png)
*Structure du projet après clonage*

### 2. Configuration des Variables d'Environnement

```bash
# Copie du fichier d'exemple
cp .env.example .env

# Édition du fichier .env
nano .env  # ou votre éditeur préféré
```

**Variables essentielles à configurer :**

```env
# ===================
# Configuration API
# ===================
API_HOST=localhost
API_PORT=8000
API_DEBUG=true

# ===================
# Base de Données
# ===================
DATABASE_URL=postgresql://postgres:password@localhost:5432/polytech_chatbot

# ===================
# OpenAI Configuration
# ===================
OPENAI_API_KEY=sk-votre-clé-openai-ici

# ===================
# Sécurité
# ===================
SECRET_KEY=votre-clé-secrète-super-sécurisée

# ===================
# Redis Cache
# ===================
REDIS_URL=redis://localhost:6379
```

### 3. Génération des Clés de Sécurité

```bash
# Génération d'une clé secrète
python -c "import secrets; print(secrets.token_urlsafe(32))"

# Génération d'un JWT secret
openssl rand -hex 32
```

## 🐳 Démarrage avec Docker

### Option 1 : Docker Compose (Recommandé)

![Docker Compose](images/docker-compose-setup.png)
*Configuration Docker Compose*

```bash
# Construction et démarrage des services
docker-compose up -d

# Vérification du statut
docker-compose ps

# Consultation des logs
docker-compose logs -f
```

### Option 2 : Démarrage Manuel

```bash
# Base de données PostgreSQL
docker run -d \
  --name polytech-postgres \
  -e POSTGRES_DB=polytech_chatbot \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=password \
  -p 5432:5432 \
  postgres:15

# Redis Cache
docker run -d \
  --name polytech-redis \
  -p 6379:6379 \
  redis:7-alpine

# Chroma DB (Base vectorielle)
docker run -d \
  --name polytech-chroma \
  -p 8001:8000 \
  chromadb/chroma:latest
```

## 🛠️ Installation Manuelle

### 1. Backend (FastAPI)

```bash
# Navigation vers le dossier backend
cd Fastapi/backend

# Création de l'environnement virtuel
python -m venv venv

# Activation de l'environnement
source venv/bin/activate  # Linux/Mac
# ou
venv\Scripts\activate  # Windows

# Installation des dépendances
pip install -r requirements.txt

# Vérification de l'installation
pip list
```

![Backend Setup](images/backend-setup.png)
*Configuration du backend*

### 2. Frontend (React)

```bash
# Navigation vers le dossier frontend
cd ../frontend

# Installation des dépendances
npm install

# Vérification de l'installation
npm list
```

![Frontend Setup](images/frontend-setup.png)
*Configuration du frontend*

### 3. Base de Données

```bash
# Retour au dossier backend
cd ../backend

# Initialisation de la base de données
python -m alembic upgrade head

# Vérification des tables
python -c "from database import engine; print(engine.table_names())"
```

## 🚀 Démarrage des Services

### Script de Démarrage Automatique

```bash
# Utilisation du script fourni
chmod +x start.sh
./start.sh
```

**Contenu du script `start.sh` :**

```bash
#!/bin/bash

echo "🚀 Démarrage du Chatbot Polytech..."

# Vérification des prérequis
echo "📋 Vérification des prérequis..."
./scripts/check_prerequisites.sh

# Démarrage des services Docker
echo "🐳 Démarrage des services..."
docker-compose up -d postgres redis chroma

# Attente de la disponibilité des services
echo "⏳ Attente des services..."
sleep 10

# Démarrage du backend
echo "🔧 Démarrage du backend..."
cd Fastapi/backend
source venv/bin/activate
uvicorn main:app --reload --host 0.0.0.0 --port 8000 &
BACKEND_PID=$!

# Démarrage du frontend
echo "🎨 Démarrage du frontend..."
cd ../frontend
npm start &
FRONTEND_PID=$!

echo "✅ Services démarrés !"
echo "🌐 Frontend: http://localhost:3000"
echo "🔧 Backend: http://localhost:8000"
echo "📚 Documentation: http://localhost:8000/docs"

# Fonction de nettoyage
cleanup() {
    echo "🛑 Arrêt des services..."
    kill $BACKEND_PID $FRONTEND_PID 2>/dev/null
    docker-compose down
    exit 0
}

# Capture des signaux d'arrêt
trap cleanup SIGINT SIGTERM

# Maintien du script en vie
wait
```

### Démarrage Manuel par Service

#### Backend
```bash
cd Fastapi/backend
source venv/bin/activate
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

#### Frontend
```bash
cd Fastapi/frontend
npm start
```

## 🔍 Vérification de l'Installation

### 1. Tests de Connectivité

![Health Check](images/health-check.png)
*Vérification de l'état des services*

```bash
# Test de l'API
curl http://localhost:8000/health

# Test de la base de données
curl http://localhost:8000/api/health/database

# Test de Redis
curl http://localhost:8000/api/health/redis

# Test de Chroma
curl http://localhost:8001/api/v1/heartbeat
```

### 2. Interface Web

Ouvrez votre navigateur et accédez à :

- **Frontend** : http://localhost:3000
- **API Documentation** : http://localhost:8000/docs
- **Monitoring** : http://localhost:8000/metrics

![First Launch Interface](images/first-launch-interface.png)
*Interface lors du premier lancement*

### 3. Tests Fonctionnels

```bash
# Test d'authentification
curl -X POST http://localhost:8000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "admin"}'

# Test de chat
curl -X POST http://localhost:8000/api/chat \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{"message": "Bonjour, comment allez-vous ?"}'
```

## 👤 Création du Premier Utilisateur

### 1. Utilisateur Admin

```bash
# Script de création d'admin
python scripts/create_admin.py

# Ou manuellement
python -c "
from database import SessionLocal
from models import User
from auth import get_password_hash

db = SessionLocal()
admin_user = User(
    username='admin',
    email='admin@polytech-sorbonne.fr',
    password_hash=get_password_hash('admin123'),
    role='admin'
)
db.add(admin_user)
db.commit()
print('Utilisateur admin créé !')
"
```

### 2. Connexion Initiale

![Admin Login](images/admin-login.png)
*Interface de connexion admin*

**Identifiants par défaut :**
- **Username** : `admin`
- **Password** : `admin123`

⚠️ **Important** : Changez le mot de passe admin immédiatement après la première connexion !

## 📊 Chargement des Données Initiales

### 1. Documents de Base

```bash
# Chargement des documents Polytech
python scripts/load_initial_data.py

# Ou manuellement
curl -X POST http://localhost:8000/api/documents/upload \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -F "file=@data/sample_documents/polytech_guide.pdf"
```

### 2. Configuration des Paramètres

![Initial Settings](images/initial-settings.png)
*Configuration des paramètres initiaux*

Accédez à l'interface d'administration pour configurer :

- **Modèle LLM** : Sélection du modèle OpenAI
- **Paramètres de chat** : Temperature, max_tokens
- **Langues supportées** : Français, Anglais
- **Thème** : Couleurs Polytech

## 🔧 Dépannage Premier Lancement

### Problèmes Courants

#### 1. Port déjà utilisé
```bash
# Vérification des ports
netstat -tulpn | grep :8000
netstat -tulpn | grep :3000

# Changement de port
export API_PORT=8001
export FRONTEND_PORT=3001
```

#### 2. Base de données inaccessible
```bash
# Vérification PostgreSQL
docker logs polytech-postgres

# Recréation de la base
docker-compose down
docker-compose up -d postgres
sleep 5
python -m alembic upgrade head
```

#### 3. Clé OpenAI invalide
```bash
# Test de la clé
curl https://api.openai.com/v1/models \
  -H "Authorization: Bearer YOUR_OPENAI_KEY"
```

#### 4. Problèmes de permissions
```bash
# Correction des permissions
chmod +x scripts/*.sh
chown -R $USER:$USER uploads/
chown -R $USER:$USER logs/
```

### Logs de Débogage

```bash
# Logs backend
tail -f logs/app.log

# Logs frontend
cd Fastapi/frontend
npm run dev

# Logs Docker
docker-compose logs -f
```

## 📈 Monitoring Initial

### 1. Métriques de Base

![Initial Metrics](images/initial-metrics.png)
*Métriques lors du premier lancement*

Vérifiez les métriques suivantes :

- **Temps de réponse** : < 2 secondes
- **Utilisation mémoire** : < 512 MB
- **Connexions DB** : Actives
- **Cache Redis** : Opérationnel

### 2. Alertes de Santé

```bash
# Script de monitoring
./scripts/health_check.sh

# Vérification continue
watch -n 5 'curl -s http://localhost:8000/health | jq .'
```

## 🎯 Prochaines Étapes

Une fois le système démarré avec succès :

1. **[Guide Utilisateur](Guide-Utilisateur)** - Apprenez à utiliser l'interface
2. **[Configuration](Configuration)** - Personnalisez les paramètres
3. **[API Documentation](API-Documentation)** - Explorez les endpoints
4. **[Déploiement](Deploiement)** - Préparez la mise en production

## 🆘 Support

En cas de problème lors du premier lancement :

- **Documentation** : [Troubleshooting](Troubleshooting)
- **Logs** : Consultez les fichiers de log
- **Support** : Contactez l'équipe technique
- **Issues** : Ouvrez un ticket sur GitHub

---

*🎉 Félicitations ! Votre chatbot Polytech est maintenant opérationnel !*
