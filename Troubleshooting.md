# 🛠️ Troubleshooting - Guide de Dépannage

## 🚨 Problèmes Courants et Solutions

### 🔧 Problèmes de Démarrage

#### 1. Port déjà utilisé

**Erreur :**
```
Error: Port 8000 is already in use
```

**Solution :**
```bash
# Identifier le processus utilisant le port
sudo netstat -tulpn | grep :8000

# Arrêter le processus
sudo kill -9 PID_NUMBER

# Ou changer le port dans .env
API_PORT=8080
```

![Port Error](images/port-error-solution.png)
*Résolution d'erreur de port*

#### 2. Services Docker non démarrés

**Erreur :**
```
Cannot connect to the Docker daemon
```

**Solution :**
```bash
# Démarrer Docker
sudo systemctl start docker

# Vérifier le statut
sudo systemctl status docker

# Ajouter utilisateur au groupe docker
sudo usermod -aG docker $USER
# Redémarrer la session
```

#### 3. Problème de permissions

**Erreur :**
```
Permission denied: '/logs/app.log'
```

**Solution :**
```bash
# Correction des permissions
sudo chown -R $USER:$USER ./
chmod +x scripts/*.sh
mkdir -p logs uploads data
chmod 755 logs uploads data
```

### 🗄️ Problèmes de Base de Données

#### 1. Connexion PostgreSQL échouée

**Erreur :**
```
FATAL: password authentication failed for user "postgres"
```

**Solution :**
```bash
# Vérifier les logs PostgreSQL
docker logs polytech-postgres

# Réinitialiser la base de données
docker-compose down
docker volume rm polytech_postgres_data
docker-compose up -d postgres

# Attendre le démarrage
sleep 10

# Recréer les tables
python -m alembic upgrade head
```

![Database Error](images/database-error-fix.png)
*Résolution d'erreur de base de données*

#### 2. Migrations échouées

**Erreur :**
```
Target database is not up to date
```

**Solution :**
```bash
# Vérifier l'état des migrations
python -m alembic current

# Forcer la mise à jour
python -m alembic upgrade head

# En cas d'échec, réinitialiser
python -m alembic downgrade base
python -m alembic upgrade head
```

#### 3. Base de données corrompue

**Erreur :**
```
FATAL: database system is corrupted
```

**Solution :**
```bash
# Arrêter tous les services
docker-compose down

# Sauvegarder si possible
docker-compose up -d postgres
docker-compose exec postgres pg_dump -U postgres polytech_chatbot > backup.sql

# Recréer la base
docker volume rm polytech_postgres_data
docker-compose up -d postgres
sleep 10

# Restaurer depuis la sauvegarde
docker-compose exec -T postgres psql -U postgres -d polytech_chatbot < backup.sql
```

### 🤖 Problèmes d'API LLM

#### 1. Clé OpenAI invalide

**Erreur :**
```
OpenAI API Error: Invalid API key
```

**Solution :**
```bash
# Vérifier la clé dans .env
grep OPENAI_API_KEY .env

# Tester la clé
curl https://api.openai.com/v1/models \
  -H "Authorization: Bearer YOUR_KEY"

# Vérifier les quotas
curl https://api.openai.com/v1/usage \
  -H "Authorization: Bearer YOUR_KEY"
```

![OpenAI Error](images/openai-error-fix.png)
*Résolution d'erreur OpenAI*

#### 2. Quota dépassé

**Erreur :**
```
Rate limit exceeded for model gpt-4
```

**Solution :**
```bash
# Changer de modèle temporairement
export MODEL_NAME="gpt-3.5-turbo"

# Ou ajouter retry logic
export MAX_RETRIES=3
export RETRY_DELAY=60
```

#### 3. Timeout de l'API

**Erreur :**
```
Timeout waiting for OpenAI response
```

**Solution :**
```bash
# Augmenter le timeout
export OPENAI_TIMEOUT=60

# Réduire max_tokens
export MAX_TOKENS=1000

# Vérifier la connexion réseau
ping api.openai.com
```

### 🔍 Problèmes de Recherche Vectorielle

#### 1. Chroma DB non accessible

**Erreur :**
```
ConnectionError: Could not connect to Chroma
```

**Solution :**
```bash
# Vérifier le statut de Chroma
docker logs polytech-chroma

# Redémarrer Chroma
docker-compose restart chroma

# Vérifier l'endpoint
curl http://localhost:8001/api/v1/heartbeat
```

#### 2. Collection vide

**Erreur :**
```
No documents found in collection
```

**Solution :**
```bash
# Vérifier les collections
curl http://localhost:8001/api/v1/collections

# Réindexer les documents
python scripts/reindex_documents.py

# Vérifier l'indexation
curl http://localhost:8001/api/v1/collections/polytech_docs/count
```

#### 3. Embeddings corrompus

**Erreur :**
```
Invalid embedding dimension
```

**Solution :**
```bash
# Supprimer et recréer la collection
curl -X DELETE http://localhost:8001/api/v1/collections/polytech_docs

# Relancer l'indexation
python scripts/create_embeddings.py
```

### 🌐 Problèmes Frontend

#### 1. Échec de compilation React

**Erreur :**
```
Module not found: Can't resolve 'react-router-dom'
```

**Solution :**
```bash
# Nettoyer et réinstaller
cd frontend
rm -rf node_modules package-lock.json
npm install

# Vérifier les dépendances
npm audit fix
```

#### 2. Erreur CORS

**Erreur :**
```
Access to XMLHttpRequest blocked by CORS policy
```

**Solution :**
```bash
# Vérifier la configuration CORS dans .env
CORS_ORIGINS=http://localhost:3000,https://yourdomain.com

# Ou dans config/app.yaml
cors:
  allow_origins: 
    - "http://localhost:3000"
    - "https://yourdomain.com"
```

#### 3. Build de production échoué

**Erreur :**
```
Build failed with exit code 1
```

**Solution :**
```bash
# Build avec plus de mémoire
NODE_OPTIONS="--max-old-space-size=4096" npm run build

# Désactiver les warnings comme erreurs
CI=false npm run build
```

### 🔒 Problèmes d'Authentification

#### 1. JWT Token invalide

**Erreur :**
```
Invalid token signature
```

**Solution :**
```bash
# Vérifier la clé secrète
grep SECRET_KEY .env

# Générer une nouvelle clé
python -c "import secrets; print(secrets.token_urlsafe(32))"

# Redémarrer l'API
docker-compose restart api
```

#### 2. Session expirée

**Erreur :**
```
Token has expired
```

**Solution :**
```bash
# Augmenter la durée de vie du token
export JWT_EXPIRE_MINUTES=60

# Ou implémenter le refresh token
export REFRESH_TOKEN_EXPIRE_DAYS=7
```

#### 3. Problème de hash de mot de passe

**Erreur :**
```
Invalid password hash
```

**Solution :**
```bash
# Réinitialiser le mot de passe admin
python scripts/reset_admin_password.py

# Ou manuellement
python -c "
from auth import get_password_hash
print(get_password_hash('nouveau_password'))
"
```

### 📊 Problèmes de Performance

#### 1. Réponses lentes

**Symptôme :** Temps de réponse > 5 secondes

**Solution :**
```bash
# Vérifier les ressources
docker stats

# Augmenter la mémoire
docker-compose up -d --scale api=2

# Optimiser PostgreSQL
# Dans postgresql.conf:
shared_buffers = 256MB
work_mem = 4MB
maintenance_work_mem = 64MB
```

![Performance Monitoring](images/performance-monitoring.png)
*Monitoring des performances*

#### 2. Consommation mémoire excessive

**Symptôme :** > 2 GB de RAM utilisée

**Solution :**
```bash
# Limiter la mémoire Docker
docker-compose up -d --memory=1g

# Optimiser Python
export PYTHONOPTIMIZE=1
export PYTHONDONTWRITEBYTECODE=1

# Configurer le garbage collector
export PYTHONHASHSEED=0
```

#### 3. Disque plein

**Symptôme :** Erreur "No space left on device"

**Solution :**
```bash
# Nettoyer les logs
docker system prune -a

# Limiter la taille des logs
# Dans docker-compose.yml:
logging:
  options:
    max-size: "10m"
    max-file: "3"

# Archiver les anciens logs
find logs/ -name "*.log" -older 7d -exec gzip {} \;
```

### 🔧 Outils de Diagnostic

#### 1. Script de diagnostic complet

**Fichier :** `scripts/diagnose.sh`

```bash
#!/bin/bash

echo "🔍 Diagnostic du système Polytech Chatbot"
echo "========================================"

# Vérification des services
echo "📋 Statut des services:"
docker-compose ps

echo "🗄️ Santé de la base de données:"
docker-compose exec postgres pg_isready -U postgres

echo "🔄 Statut Redis:"
docker-compose exec redis redis-cli ping

echo "🤖 Test API:"
curl -s http://localhost:8000/health | jq .

echo "📊 Utilisation des ressources:"
docker stats --no-stream

echo "📝 Dernières erreurs:"
tail -20 logs/app.log | grep ERROR

echo "🌐 Connectivité réseau:"
ping -c 3 api.openai.com

echo "✅ Diagnostic terminé"
```

#### 2. Monitoring en temps réel

```bash
# Surveillance des logs
tail -f logs/app.log | grep -E "(ERROR|WARNING|CRITICAL)"

# Monitoring des ressources
watch -n 5 'docker stats --no-stream'

# Surveillance des connexions
watch -n 10 'netstat -tuln | grep -E ":(8000|5432|6379|8001)"'
```

#### 3. Tests de charge

```bash
# Test avec Apache Bench
ab -n 1000 -c 10 http://localhost:8000/health

# Test avec curl
for i in {1..100}; do
  curl -s http://localhost:8000/health > /dev/null
  echo "Test $i terminé"
done
```

### 🛡️ Sécurité et Récupération

#### 1. Sauvegarde d'urgence

```bash
#!/bin/bash
# Script de sauvegarde d'urgence

BACKUP_DIR="/backups/$(date +%Y%m%d_%H%M%S)"
mkdir -p $BACKUP_DIR

# Sauvegarde base de données
docker-compose exec postgres pg_dump -U postgres polytech_chatbot > $BACKUP_DIR/database.sql

# Sauvegarde fichiers
cp -r uploads/ $BACKUP_DIR/
cp -r logs/ $BACKUP_DIR/
cp .env $BACKUP_DIR/

# Sauvegarde configuration
cp -r config/ $BACKUP_DIR/

echo "Sauvegarde terminée dans $BACKUP_DIR"
```

#### 2. Récupération après incident

```bash
#!/bin/bash
# Script de récupération

echo "🚨 Récupération d'urgence..."

# Arrêt des services
docker-compose down

# Nettoyage
docker system prune -f

# Restauration depuis sauvegarde
BACKUP_DIR="/backups/20240716_143000"  # Dernière sauvegarde

# Restauration fichiers
cp -r $BACKUP_DIR/uploads/ ./
cp -r $BACKUP_DIR/config/ ./
cp $BACKUP_DIR/.env ./

# Redémarrage
docker-compose up -d

# Restauration base de données
sleep 30
docker-compose exec -T postgres psql -U postgres -d polytech_chatbot < $BACKUP_DIR/database.sql

echo "✅ Récupération terminée"
```

### 📞 Support et Escalade

#### Niveaux de Support

1. **Niveau 1 - Auto-dépannage**
   - Consultation de cette documentation
   - Utilisation des scripts de diagnostic
   - Redémarrage des services

2. **Niveau 2 - Support technique**
   - Email : tech-support@polytech-sorbonne.fr
   - Discord : [Serveur Polytech Dev](https://discord.gg/polytech)
   - GitHub Issues : Problèmes reproductibles

3. **Niveau 3 - Escalade**
   - Incidents critiques
   - Problèmes de sécurité
   - Contact direct développeur

#### Informations à fournir

Lors d'une demande de support, incluez :

```bash
# Informations système
uname -a
docker --version
docker-compose --version

# Statut des services
docker-compose ps

# Logs récents
tail -100 logs/app.log

# Configuration (sans secrets)
grep -v "API_KEY\|SECRET\|PASSWORD" .env

# Erreurs spécifiques
# Copier-coller l'erreur exacte
```

### 🔮 Prévention des Problèmes

#### 1. Monitoring proactif

```bash
# Cron job pour surveillance
# Ajouter dans crontab -e:
*/5 * * * * /path/to/scripts/health_check.sh

# Alertes par email
*/15 * * * * /path/to/scripts/check_and_alert.sh
```

#### 2. Mise à jour automatique

```bash
# Script de mise à jour automatique
#!/bin/bash
cd /path/to/polytech-chatbot
git pull origin main
docker-compose build --no-cache
docker-compose up -d
```

#### 3. Maintenance préventive

```bash
# Nettoyage hebdomadaire
0 2 * * 0 /path/to/scripts/weekly_cleanup.sh

# Sauvegarde quotidienne
0 3 * * * /path/to/scripts/daily_backup.sh

# Vérification des certificats
0 9 * * 1 /path/to/scripts/check_certificates.sh
```

---

*En cas de problème persistant non résolu par ce guide, n'hésitez pas à contacter le [support technique](Contact) avec les informations de diagnostic.*
