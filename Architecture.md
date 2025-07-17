# 🏗️ Architecture du Système

## Vue d'ensemble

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
    classDef frontend fill:#e3f2fd,stroke:#90caf9,stroke-width:2px,color:#1976d2
    classDef backend fill:#fce4ec,stroke:#f48fb1,stroke-width:2px,color:#c2185b
    classDef sources fill:#fff3e0,stroke:#ffcc02,stroke-width:2px,color:#f57c00
    classDef storage fill:#f3e5f5,stroke:#ce93d8,stroke-width:2px,color:#7b1fa2
    classDef rag fill:#e8f5e8,stroke:#a5d6a7,stroke-width:2px,color:#388e3c
    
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


## 📊 Diagramme de Séquence

![Sequence Diagram](images/sequence-diagram.png)
*Diagramme de séquence pour une requête utilisateur*

## 🗄️ Modèle de Données

### Schéma de Base de Données

![Database Schema](images/database-schema.png)
*Schéma de la base de données*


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

## 📚 Documentation Technique

- [API Reference](API-Reference)
- [Modèles de Données](Data-Models)
- [Guides de Développement](Development-Guide)
- [Tests](Tests)