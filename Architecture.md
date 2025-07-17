# 🏗️ Architecture du Système

## Vue d'ensemble

```mermaid
flowchart TD
  subgraph A[Bloc Parent]
    B[Bloc Enfant 1]
    C[Bloc Enfant 2]
  end
  D[Bloc Externe] --> A
  B --> C
  C --> D
```

```mermaid
flowchart TD
    %% Utilisateur
    USER[👤 Utilisateur]
    
    %% Frontend
    subgraph FRONTEND[🖥️ Frontend - React]
        CHAT[💬 Interface Chat]
        ADMIN[⚙️ Administration]
        STATS[📊 Statistiques]
        SOURCES_UI[📁 Gestion Sources]
        SCRAPING_UI[🔍 Interface Scraping]
    end
    
    %% Backend API
    subgraph BACKEND[🚀 Backend - FastAPI]
        API[🌐 API Endpoints]
        RAG_SYSTEM[🧠 Système RAG Intelligent]
        INTENT[🎯 Analyse d'Intention]
        ROUTER[🔀 Routage Intelligent]
        
        subgraph RAG_STRATEGIES[💡 Stratégies RAG]
            RAG_GENERAL[📚 RAG Général<br/>Témoignages]
            RAG_SYLLABUS[📖 Cours Spécifique<br/>Syllabus]
            RAG_TOC[📋 Vue d'Ensemble<br/>TOC]
            DIRECT[💭 Réponse Directe]
        end
        
        LLM[🤖 OpenAI GPT-4o-mini]
        MONITORING[📈 Monitoring & Logs]
    end
    
    %% Gestion des Sources
    subgraph SOURCES[📂 Gestion des Sources]
        SCRAPING[🕷️ Scraping Web]
        PDF_HANDLER[📄 Traitement PDF]
        DOC_VALIDATION[✅ Validation Documents]
        VECTORIZATION[🔢 Vectorisation]
        EMBEDDINGS[🎯 Génération Embeddings]
        CORPUS_MGMT[📦 Gestion Corpus]
    end
    
    %% Stockage
    subgraph STORAGE[💾 Stockage]
        CHROMADB[(🔍 ChromaDB<br/>Embeddings)]
        SQLITE[(📊 SQLite<br/>Logs & Stats)]
        FILES[(📁 Fichiers<br/>PDF & JSON)]
    end
    
    %% Connexions principales
    USER --> FRONTEND
    FRONTEND --> BACKEND
    BACKEND --> SOURCES
    SOURCES --> STORAGE
    
    %% Connexions détaillées Frontend
    CHAT --> API
    ADMIN --> API
    STATS --> MONITORING
    SOURCES_UI --> SCRAPING
    SCRAPING_UI --> SCRAPING
    
    %% Connexions Backend
    API --> RAG_SYSTEM
    RAG_SYSTEM --> INTENT
    INTENT --> ROUTER
    ROUTER --> RAG_STRATEGIES
    RAG_STRATEGIES --> LLM
    RAG_STRATEGIES --> STORAGE
    LLM --> MONITORING
    
    %% Connexions Sources
    SCRAPING --> DOC_VALIDATION
    PDF_HANDLER --> DOC_VALIDATION
    DOC_VALIDATION --> VECTORIZATION
    VECTORIZATION --> EMBEDDINGS
    EMBEDDINGS --> CORPUS_MGMT
    CORPUS_MGMT --> CHROMADB
    
    %% Connexions Stockage
    MONITORING --> SQLITE
    CORPUS_MGMT --> FILES
    
    %% Styles
    classDef frontend fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef backend fill:#e74c3c,stroke:#c0392b,stroke-width:2px,color:#fff
    classDef sources fill:#f39c12,stroke:#e67e22,stroke-width:2px,color:#fff
    classDef storage fill:#34495e,stroke:#2c3e50,stroke-width:2px,color:#fff
    classDef rag fill:#9b59b6,stroke:#8e44ad,stroke-width:2px,color:#fff
    
    class FRONTEND,CHAT,ADMIN,STATS,SOURCES_UI,SCRAPING_UI frontend
    class BACKEND,API,RAG_SYSTEM,INTENT,ROUTER,LLM,MONITORING backend
    class RAG_GENERAL,RAG_SYLLABUS,RAG_TOC,DIRECT rag
    class SOURCES,SCRAPING,PDF_HANDLER,DOC_VALIDATION,VECTORIZATION,EMBEDDINGS,CORPUS_MGMT sources
    class STORAGE,CHROMADB,SQLITE,FILES storage
```
*Diagramme général de l'architecture du chatbot RAG*

Le système est construit selon une architecture microservices avec les composants suivants :

## 🔧 Composants Principaux

### Backend (FastAPI)
- **API REST** : Gestion des requêtes et réponses
- **Moteur RAG** : Traitement des documents et génération de réponses
- **Base de données vectorielle** : Stockage des embeddings
- **Authentification** : Gestion des utilisateurs et sessions

![Backend Architecture](images/backend-diagram.png)
*Architecture détaillée du backend*

### Frontend (React/Next.js)
- **Interface Chat** : Interface utilisateur interactive
- **Dashboard Admin** : Panneau d'administration
- **Gestion des fichiers** : Upload et gestion des documents

![Frontend Architecture](images/frontend-diagram.png)
*Architecture du frontend*

## 🔄 Flux de Données

```mermaid
graph LR
    A[Utilisateur] --> B[Frontend]
    B --> C[API Gateway]
    C --> D[Backend FastAPI]
    D --> E[Base Vectorielle]
    D --> F[LLM]
    F --> D
    D --> C
    C --> B
    B --> A
```

## 📊 Diagramme de Séquence

![Sequence Diagram](images/sequence-diagram.png)
*Diagramme de séquence pour une requête utilisateur*

## 🗄️ Modèle de Données

### Schéma de Base de Données

![Database Schema](images/database-schema.png)
*Schéma de la base de données*

### Structure des Documents

```yaml
Document:
  id: string
  title: string
  content: string
  embeddings: vector
  metadata:
    created_at: datetime
    updated_at: datetime
    file_type: string
    source: string
```

## 🛠️ Technologies Utilisées

| Composant | Technologie | Version |
|-----------|-------------|---------|
| Backend | FastAPI | 0.104+ |
| Frontend | React | 18+ |
| Base de données | PostgreSQL | 15+ |
| Vectorielle | Chroma/Pinecone | Latest |
| LLM | OpenAI/Mistral | Latest |
| Container | Docker | 24+ |

## 🚀 Déploiement

![Deployment Diagram](images/deployment-diagram.png)
*Architecture de déploiement*

### Environnements

- **Development** : Local avec Docker Compose
- **Staging** : Kubernetes sur cloud
- **Production** : Kubernetes avec load balancing

## 🔒 Sécurité

### Authentification
- JWT tokens
- OAuth 2.0
- Rate limiting
- CORS configuration

### Chiffrement
- HTTPS/TLS
- Chiffrement des données sensibles
- Hashage des mots de passe

## 📈 Performance

### Métriques Cibles
- Temps de réponse : < 2s
- Disponibilité : 99.9%
- Throughput : 100 req/s

### Optimisations
- Cache Redis
- Indexation vectorielle
- Lazy loading
- Pagination

## 🔍 Monitoring

![Monitoring Dashboard](images/monitoring-dashboard.png)
*Dashboard de monitoring*

### Outils
- Prometheus
- Grafana
- ELK Stack
- Sentry

## 🔧 Configuration

### Variables d'environnement
```env
# API Configuration
API_HOST=localhost
API_PORT=8000
API_DEBUG=false

# Database
DATABASE_URL=postgresql://user:pass@localhost/db
VECTOR_DB_URL=http://localhost:8001

# LLM Configuration
OPENAI_API_KEY=sk-...
MODEL_NAME=gpt-4

# Security
SECRET_KEY=your-secret-key
JWT_ALGORITHM=HS256
```

### Fichiers de configuration
- `config/app.yaml` : Configuration principale
- `config/database.yaml` : Configuration BDD
- `config/llm.yaml` : Configuration LLM

## 📚 Documentation Technique

- [API Reference](API-Reference)
- [Modèles de Données](Data-Models)
- [Guides de Développement](Development-Guide)
- [Tests](Tests)