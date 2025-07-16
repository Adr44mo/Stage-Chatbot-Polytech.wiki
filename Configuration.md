# 🔧 Configuration du Système

## 📋 Vue d'ensemble

![Configuration Overview](images/configuration-overview.png)
*Aperçu de la configuration système*

Ce guide détaille la configuration du chatbot RAG pour différents environnements.

## ⚙️ Configuration Générale

### Fichier Principal

**Localisation** : `config/app.yaml`

```yaml
# Configuration principale
app:
  name: "Polytech Chatbot RAG"
  version: "1.0.0"
  environment: "development"  # development, staging, production
  debug: true
  
# Serveur
server:
  host: "localhost"
  port: 8000
  workers: 4
  reload: true
  
# CORS
cors:
  allow_origins: ["http://localhost:3000"]
  allow_methods: ["GET", "POST", "PUT", "DELETE"]
  allow_headers: ["*"]
  allow_credentials: true
```

### Variables d'Environnement

**Fichier** : `.env`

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
DATABASE_URL=postgresql://user:password@localhost:5432/polytech_chatbot
DATABASE_POOL_SIZE=10
DATABASE_POOL_OVERFLOW=20

# ===================
# Base Vectorielle
# ===================
VECTOR_DB_TYPE=chroma  # chroma, pinecone, weaviate
VECTOR_DB_URL=http://localhost:8001
VECTOR_DB_COLLECTION=polytech_docs
VECTOR_DIMENSIONS=1536

# ===================
# LLM Configuration
# ===================
LLM_PROVIDER=openai  # openai, mistral, huggingface
OPENAI_API_KEY=sk-your-openai-key
MODEL_NAME=gpt-4
MODEL_TEMPERATURE=0.7
MAX_TOKENS=2000

# ===================
# Sécurité
# ===================
SECRET_KEY=your-super-secret-key-change-this
JWT_ALGORITHM=HS256
JWT_EXPIRE_MINUTES=30
PASSWORD_HASH_ALGORITHM=bcrypt

# ===================
# Redis Cache
# ===================
REDIS_URL=redis://localhost:6379
REDIS_PASSWORD=
REDIS_DB=0
CACHE_TTL=3600

# ===================
# Stockage Fichiers
# ===================
UPLOAD_DIR=/uploads
MAX_FILE_SIZE=10MB
ALLOWED_EXTENSIONS=pdf,txt,docx,md

# ===================
# Logging
# ===================
LOG_LEVEL=INFO
LOG_FORMAT=json
LOG_FILE=/logs/app.log
```

## 🗄️ Configuration Base de Données

### PostgreSQL

**Fichier** : `config/database.yaml`

```yaml
database:
  primary:
    host: localhost
    port: 5432
    name: polytech_chatbot
    user: postgres
    password: password
    pool_size: 10
    pool_overflow: 20
    pool_timeout: 30
    pool_recycle: 3600
    
  migrations:
    directory: alembic/versions
    auto_upgrade: true
    
  backup:
    enabled: true
    schedule: "0 2 * * *"  # Tous les jours à 2h
    retention_days: 30
```

### Schema SQL

![Database Schema](images/database-schema-detailed.png)
*Schéma détaillé de la base de données*

```sql
-- Table des utilisateurs
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) DEFAULT 'user',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);

-- Table des documents
CREATE TABLE documents (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    file_path VARCHAR(500),
    file_type VARCHAR(50),
    source VARCHAR(100),
    metadata JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    indexed_at TIMESTAMP
);

-- Table des conversations
CREATE TABLE conversations (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    title VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Table des messages
CREATE TABLE messages (
    id SERIAL PRIMARY KEY,
    conversation_id INTEGER REFERENCES conversations(id),
    content TEXT NOT NULL,
    role VARCHAR(20) NOT NULL,  -- user, assistant, system
    metadata JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## 🤖 Configuration LLM

### OpenAI

**Fichier** : `config/llm/openai.yaml`

```yaml
openai:
  api_key: ${OPENAI_API_KEY}
  model: "gpt-4"
  temperature: 0.7
  max_tokens: 2000
  top_p: 1.0
  frequency_penalty: 0.0
  presence_penalty: 0.0
  
  # Modèles disponibles
  models:
    chat: "gpt-4"
    embedding: "text-embedding-ada-002"
    
  # Limites
  rate_limits:
    requests_per_minute: 60
    tokens_per_minute: 40000
    
  # Retry policy
  retry:
    max_attempts: 3
    exponential_backoff: true
    initial_delay: 1
```

### Mistral AI

**Fichier** : `config/llm/mistral.yaml`

```yaml
mistral:
  api_key: ${MISTRAL_API_KEY}
  model: "mistral-medium"
  temperature: 0.7
  max_tokens: 2000
  
  # Configuration spécifique
  safe_mode: false
  random_seed: null
  
  # Endpoints
  endpoints:
    chat: "https://api.mistral.ai/v1/chat/completions"
    embedding: "https://api.mistral.ai/v1/embeddings"
```

## 🔍 Configuration Recherche Vectorielle

### Chroma

**Fichier** : `config/vector/chroma.yaml`

```yaml
chroma:
  host: localhost
  port: 8001
  
  # Collections
  collections:
    documents:
      name: "polytech_docs"
      distance_function: "cosine"
      embedding_function: "openai"
      
  # Indexation
  indexing:
    chunk_size: 1000
    chunk_overlap: 200
    batch_size: 100
    
  # Performance
  performance:
    cache_size: 1000
    persist_directory: "/data/chroma"
    anonymized_telemetry: false
```

### Pinecone

**Fichier** : `config/vector/pinecone.yaml`

```yaml
pinecone:
  api_key: ${PINECONE_API_KEY}
  environment: "us-east1-gcp"
  
  # Index
  index:
    name: "polytech-chatbot"
    dimension: 1536
    metric: "cosine"
    pod_type: "p1.x1"
    
  # Namespace
  namespace: "documents"
  
  # Batch configuration
  batch_size: 100
  upsert_timeout: 30
```

## 🔐 Configuration Sécurité

### Authentification JWT

**Fichier** : `config/security/jwt.yaml`

```yaml
jwt:
  secret_key: ${SECRET_KEY}
  algorithm: "HS256"
  expire_minutes: 30
  
  # Refresh tokens
  refresh_token:
    expire_days: 7
    
  # Blacklist
  blacklist:
    enabled: true
    redis_key: "jwt_blacklist"
```

### OAuth Configuration

**Fichier** : `config/security/oauth.yaml`

```yaml
oauth:
  # Google OAuth
  google:
    client_id: ${GOOGLE_CLIENT_ID}
    client_secret: ${GOOGLE_CLIENT_SECRET}
    redirect_uri: "http://localhost:3000/auth/google/callback"
    
  # Microsoft OAuth
  microsoft:
    client_id: ${MICROSOFT_CLIENT_ID}
    client_secret: ${MICROSOFT_CLIENT_SECRET}
    tenant_id: ${MICROSOFT_TENANT_ID}
    redirect_uri: "http://localhost:3000/auth/microsoft/callback"
```

### Rate Limiting

**Fichier** : `config/security/rate_limit.yaml`

```yaml
rate_limit:
  # Limites par endpoint
  endpoints:
    "/api/chat":
      requests: 100
      window: 60  # secondes
      
    "/api/auth/login":
      requests: 5
      window: 60
      
    "/api/documents/upload":
      requests: 10
      window: 300
      
  # Configuration Redis
  redis:
    url: ${REDIS_URL}
    key_prefix: "rate_limit:"
    
  # Réponse en cas de limite dépassée
  response:
    status_code: 429
    message: "Trop de requêtes. Veuillez réessayer plus tard."
```

## 📊 Configuration Monitoring

### Prometheus

**Fichier** : `config/monitoring/prometheus.yaml`

```yaml
prometheus:
  enabled: true
  port: 9090
  path: "/metrics"
  
  # Métriques personnalisées
  custom_metrics:
    - name: "chat_requests_total"
      type: "counter"
      description: "Nombre total de requêtes chat"
      
    - name: "response_time_seconds"
      type: "histogram"
      description: "Temps de réponse des requêtes"
      
    - name: "active_users"
      type: "gauge"
      description: "Nombre d'utilisateurs actifs"
```

### Grafana

**Fichier** : `config/monitoring/grafana.yaml`

```yaml
grafana:
  host: localhost
  port: 3001
  
  # Dashboards
  dashboards:
    - name: "Application Overview"
      path: "/dashboards/app-overview.json"
      
    - name: "Performance Metrics"
      path: "/dashboards/performance.json"
      
    - name: "Error Tracking"
      path: "/dashboards/errors.json"
      
  # Alertes
  alerts:
    - name: "High Error Rate"
      condition: "error_rate > 0.05"
      notification: "slack"
      
    - name: "High Response Time"
      condition: "response_time_p95 > 2s"
      notification: "email"
```

## 🚀 Configuration Déploiement

### Docker

**Fichier** : `docker-compose.yml`

```yaml
version: '3.8'

services:
  # Backend API
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=${DATABASE_URL}
      - REDIS_URL=${REDIS_URL}
      - OPENAI_API_KEY=${OPENAI_API_KEY}
    depends_on:
      - postgres
      - redis
    volumes:
      - ./uploads:/uploads
      - ./logs:/logs
      
  # Base de données
  postgres:
    image: postgres:15
    environment:
      - POSTGRES_DB=polytech_chatbot
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
      
  # Cache Redis
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
      
  # Base vectorielle
  chroma:
    image: chromadb/chroma:latest
    ports:
      - "8001:8000"
    volumes:
      - chroma_data:/chroma/chroma
      
  # Frontend
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    depends_on:
      - api
    environment:
      - REACT_APP_API_URL=http://localhost:8000

volumes:
  postgres_data:
  redis_data:
  chroma_data:
```

### Kubernetes

**Fichier** : `k8s/deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: polytech-chatbot-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: polytech-chatbot-api
  template:
    metadata:
      labels:
        app: polytech-chatbot-api
    spec:
      containers:
      - name: api
        image: polytech-chatbot:latest
        ports:
        - containerPort: 8000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: url
        - name: OPENAI_API_KEY
          valueFrom:
            secretKeyRef:
              name: llm-secret
              key: openai-key
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8000
          initialDelaySeconds: 5
          periodSeconds: 5
```

## 📝 Configuration Logging

### Structure des Logs

**Fichier** : `config/logging.yaml`

```yaml
logging:
  version: 1
  disable_existing_loggers: false
  
  formatters:
    default:
      format: "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
      
    json:
      format: '{"timestamp": "%(asctime)s", "level": "%(levelname)s", "logger": "%(name)s", "message": "%(message)s", "module": "%(module)s", "function": "%(funcName)s", "line": %(lineno)d}'
      
  handlers:
    console:
      class: logging.StreamHandler
      level: INFO
      formatter: default
      stream: ext://sys.stdout
      
    file:
      class: logging.handlers.RotatingFileHandler
      level: INFO
      formatter: json
      filename: /logs/app.log
      maxBytes: 10485760  # 10MB
      backupCount: 5
      
    error_file:
      class: logging.handlers.RotatingFileHandler
      level: ERROR
      formatter: json
      filename: /logs/error.log
      maxBytes: 10485760
      backupCount: 5
      
  root:
    level: INFO
    handlers: [console, file]
    
  loggers:
    uvicorn:
      level: INFO
      handlers: [console, file]
      propagate: no
      
    sqlalchemy:
      level: WARNING
      handlers: [file]
      propagate: no
```

## 🔄 Configuration par Environnement

### Development

**Fichier** : `config/environments/development.yaml`

```yaml
environment: development
debug: true
hot_reload: true

database:
  echo: true  # Log SQL queries
  
logging:
  level: DEBUG
  
security:
  cors:
    allow_origins: ["*"]
    
monitoring:
  enabled: false
```

### Production

**Fichier** : `config/environments/production.yaml`

```yaml
environment: production
debug: false
hot_reload: false

database:
  echo: false
  pool_size: 20
  
logging:
  level: INFO
  
security:
  cors:
    allow_origins: ["https://chatbot.polytech-sorbonne.fr"]
    
monitoring:
  enabled: true
  
performance:
  cache_ttl: 3600
  max_workers: 8
```

## 🛠️ Outils de Configuration

### Script d'Initialisation

**Fichier** : `scripts/setup.sh`

```bash
#!/bin/bash

# Configuration initiale du système
echo "🚀 Configuration du chatbot Polytech..."

# Vérification des prérequis
echo "📋 Vérification des prérequis..."
command -v python3 >/dev/null 2>&1 || { echo "Python 3 requis"; exit 1; }
command -v node >/dev/null 2>&1 || { echo "Node.js requis"; exit 1; }
command -v docker >/dev/null 2>&1 || { echo "Docker requis"; exit 1; }

# Création des dossiers
echo "📁 Création des dossiers..."
mkdir -p {logs,uploads,data/chroma,backups}

# Configuration des variables d'environnement
echo "⚙️ Configuration des variables d'environnement..."
if [ ! -f .env ]; then
    cp .env.example .env
    echo "Veuillez configurer le fichier .env"
fi

# Installation des dépendances
echo "📦 Installation des dépendances..."
pip install -r requirements.txt
cd frontend && npm install && cd ..

# Initialisation de la base de données
echo "🗄️ Initialisation de la base de données..."
python -m alembic upgrade head

# Création de l'utilisateur admin
echo "👤 Création de l'utilisateur admin..."
python scripts/create_admin.py

echo "✅ Configuration terminée !"
```

### Validation de Configuration

**Fichier** : `scripts/validate_config.py`

```python
#!/usr/bin/env python3

import os
import yaml
import sys
from pathlib import Path

def validate_config():
    """Valide la configuration du système"""
    
    errors = []
    
    # Vérification des fichiers requis
    required_files = [
        '.env',
        'config/app.yaml',
        'config/database.yaml',
        'config/llm/openai.yaml'
    ]
    
    for file_path in required_files:
        if not Path(file_path).exists():
            errors.append(f"Fichier manquant: {file_path}")
    
    # Vérification des variables d'environnement
    required_env_vars = [
        'DATABASE_URL',
        'OPENAI_API_KEY',
        'SECRET_KEY',
        'REDIS_URL'
    ]
    
    for var in required_env_vars:
        if not os.getenv(var):
            errors.append(f"Variable d'environnement manquante: {var}")
    
    # Validation des fichiers YAML
    try:
        with open('config/app.yaml', 'r') as f:
            yaml.safe_load(f)
    except yaml.YAMLError as e:
        errors.append(f"Erreur YAML app.yaml: {e}")
    
    if errors:
        print("❌ Erreurs de configuration:")
        for error in errors:
            print(f"  - {error}")
        sys.exit(1)
    else:
        print("✅ Configuration valide !")

if __name__ == "__main__":
    validate_config()
```

---

*Pour plus d'informations sur la configuration, consultez la [documentation technique](Architecture) ou contactez l'équipe [DevOps](Contact)*
