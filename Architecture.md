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
        SCRAPING_UI[🔍 Interface Scraping]
        SOURCES_UI[📁 Gestion Sources]
    end
    
    %% Backend API
    subgraph BACKEND[🚀 Backend - FastAPI]
        API[🌐 API Endpoints]
        RAG_SYSTEM[🧠 Système RAG Intelligent]
        INTENT[🎯 Analyse d'Intention]
        ROUTER[🔀 Routage Intelligent]
        
        subgraph RAG_STRATEGIES[💡 Stratégies RAG]
            RAG_GENERAL[📚 RAG Général<br/>📖 Cours]
            RAG_TOC[📋 Vue d'Ensemble<br/>TOC<br/>Syllabus]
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
        SQLITE[(📊 SQLite<br/>Logs & Stats)]
        FILES[(📁 Fichiers<br/>PDF & JSON)]
        CHROMADB[(🔍 ChromaDB<br/>Embeddings)]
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
    SOURCES_UI --> PDF_HANDLER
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

```mermaid
graph TB
    subgraph "🚀 Backend FastAPI"
        API[🌐 API Endpoints]
        AUTH[🔐 Authentication]
        MIDDLEWARE[⚙️ Middleware]
        
        subgraph "🧠 Core Services"
            RAG[🤖 RAG Service]
            INTENT[🎯 Intent Analysis]
            ROUTER[🔀 Query Router]
            LLM[🤖 LLM Interface]
        end
        
        subgraph "📊 Data Layer"
            DB[🗄️ Database]
            CACHE[⚡ Redis Cache]
            VECTOR[🔍 Vector Store]
        end
        
        subgraph "🔧 Utils"
            LOGGER[📝 Logger]
            MONITOR[📈 Monitoring]
            VALIDATOR[✅ Validator]
        end
    end
    
    API --> AUTH
    AUTH --> MIDDLEWARE
    MIDDLEWARE --> RAG
    RAG --> INTENT
    INTENT --> ROUTER
    ROUTER --> LLM
    LLM --> DB
    DB --> CACHE
    CACHE --> VECTOR
    
    LOGGER --> MONITOR
    VALIDATOR --> RAG
    
    classDef service fill:#fce4ec,stroke:#f48fb1,stroke-width:2px,color:#c2185b
    classDef data fill:#f3e5f5,stroke:#ce93d8,stroke-width:2px,color:#7b1fa2
    classDef util fill:#e8f5e8,stroke:#a5d6a7,stroke-width:2px,color:#388e3c
    
    class API,AUTH,MIDDLEWARE,RAG,INTENT,ROUTER,LLM service
    class DB,CACHE,VECTOR data
    class LOGGER,MONITOR,VALIDATOR util
```
*Architecture détaillée du backend*

### Frontend (React/Next.js)
- **Interface Chat** : Interface utilisateur interactive
- **Dashboard Admin** : Panneau d'administration
- **Gestion des fichiers** : Upload et gestion des documents

```mermaid
graph TB
    subgraph "🖥️ Frontend React"
        ROUTER[🔀 React Router]
        
        subgraph "📱 Components"
            CHAT[💬 Chat Interface]
            ADMIN[⚙️ Admin Panel]
            STATS[📊 Statistics]
            UPLOAD[📁 File Upload]
            SCRAPING[🔍 Scraping UI]
        end
        
        subgraph "🔧 Services"
            API_CLIENT[🌐 API Client]
            AUTH_SERVICE[🔐 Auth Service]
            WEBSOCKET[🔌 WebSocket]
            STORE[🗂️ State Store]
        end
        
        subgraph "🎨 UI Components"
            LAYOUT[🖼️ Layout]
            FORMS[📝 Forms]
            MODALS[🪟 Modals]
            CHARTS[📈 Charts]
        end
    end
    
    ROUTER --> CHAT
    ROUTER --> ADMIN
    ROUTER --> STATS
    ROUTER --> UPLOAD
    ROUTER --> SCRAPING
    
    CHAT --> API_CLIENT
    ADMIN --> API_CLIENT
    STATS --> API_CLIENT
    UPLOAD --> API_CLIENT
    SCRAPING --> API_CLIENT
    
    API_CLIENT --> AUTH_SERVICE
    API_CLIENT --> WEBSOCKET
    WEBSOCKET --> STORE
    
    CHAT --> LAYOUT
    ADMIN --> FORMS
    STATS --> CHARTS
    UPLOAD --> MODALS
    
    classDef component fill:#e3f2fd,stroke:#90caf9,stroke-width:2px,color:#1976d2
    classDef service fill:#fff3e0,stroke:#ffcc02,stroke-width:2px,color:#f57c00
    classDef ui fill:#e8f5e8,stroke:#a5d6a7,stroke-width:2px,color:#388e3c
    
    class ROUTER,CHAT,ADMIN,STATS,UPLOAD,SCRAPING component
    class API_CLIENT,AUTH_SERVICE,WEBSOCKET,STORE service
    class LAYOUT,FORMS,MODALS,CHARTS ui
```
*Architecture du frontend*


## 📊 Diagramme de Séquence

```mermaid
sequenceDiagram
    participant U as 👤 Utilisateur
    participant F as 🖥️ Frontend
    participant A as 🌐 API
    participant R as 🧠 RAG System
    participant I as 🎯 Intent Analysis
    participant RT as 🔀 Router
    participant L as 🤖 LLM
    participant V as 🔍 Vector DB
    participant D as 🗄️ Database
    
    U->>F: Pose une question
    F->>A: POST /api/chat
    A->>R: Traite la requête
    R->>I: Analyse l'intention
    I->>RT: Détermine la stratégie
    
    alt Stratégie RAG
        RT->>V: Recherche documents similaires
        V-->>RT: Retourne contexte
        RT->>L: Question + Contexte
    else Réponse directe
        RT->>L: Question seule
    end
    
    L-->>RT: Génère réponse
    RT->>D: Sauvegarde interaction
    RT-->>R: Réponse formatée
    R-->>A: Réponse JSON
    A-->>F: Réponse HTTP
    F-->>U: Affiche la réponse
    
    Note over U,D: Temps de réponse: ~2-3 secondes
```
*Diagramme de séquence pour une requête utilisateur*

## 🗄️ Modèle de Données

### Schéma de Base de Données

```mermaid
erDiagram
    USERS {
        int id PK
        string username UK
        string email UK
        string password_hash
        string role
        datetime created_at
        datetime updated_at
        boolean is_active
    }
    
    CONVERSATIONS {
        int id PK
        int user_id FK
        string title
        datetime created_at
        datetime updated_at
    }
    
    MESSAGES {
        int id PK
        int conversation_id FK
        text content
        string role
        json metadata
        datetime created_at
    }
    
    DOCUMENTS {
        int id PK
        string title
        text content
        string file_path
        string file_type
        string source
        json metadata
        datetime created_at
        datetime updated_at
        datetime indexed_at
    }
    
    EMBEDDINGS {
        int id PK
        int document_id FK
        string chunk_text
        vector embedding
        json metadata
        datetime created_at
    }
    
    INTERACTIONS {
        int id PK
        int user_id FK
        int conversation_id FK
        string session_id
        text query
        text response
        string strategy_used
        json intent_analysis
        json processing_steps
        int context_docs_count
        int sources_count
        float response_time
        int total_input_tokens
        int total_output_tokens
        int grand_total_tokens
        float total_cost_usd
        boolean success
        text error
        json metadata
        datetime created_at
    }
    
    TOKEN_OPERATIONS {
        int id PK
        int interaction_id FK
        string operation
        string model
        int input_tokens
        int output_tokens
        int total_tokens
        float cost_usd
        datetime timestamp
    }
    
    CONTEXT_DOCUMENTS {
        int id PK
        int interaction_id FK
        text content_preview
        json metadata
        datetime created_at
    }
    
    SYSTEM_STATISTICS {
        int id PK
        string stat_name UK
        json stat_value
        datetime last_updated
    }
    
    USERS ||--o{ CONVERSATIONS : has
    CONVERSATIONS ||--o{ MESSAGES : contains
    USERS ||--o{ INTERACTIONS : makes
    CONVERSATIONS ||--o{ INTERACTIONS : includes
    DOCUMENTS ||--o{ EMBEDDINGS : generates
    INTERACTIONS ||--o{ TOKEN_OPERATIONS : tracks
    INTERACTIONS ||--o{ CONTEXT_DOCUMENTS : uses

```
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

## 📈 Architecture des Statistiques Persistantes

### Principe de Séparation
Les statistiques sont stockées de manière **indépendante** des conversations pour assurer leur persistance même après suppression des données individuelles.

### Tables de Statistiques Agrégées

```mermaid
erDiagram
    DAILY_STATISTICS {
        int id PK
        date stat_date UK
        int total_requests
        int total_users
        int successful_requests
        int failed_requests
        int total_input_tokens
        int total_output_tokens
        int grand_total_tokens
        float total_cost_usd
        float avg_response_time
        float min_response_time
        float max_response_time
        json intent_breakdown
        json strategy_breakdown
        json speciality_breakdown
        json error_types
        datetime created_at
        datetime updated_at
    }
    
    MONTHLY_STATISTICS {
        int id PK
        int year
        int month
        string month_key UK
        int total_requests
        int unique_users
        int total_conversations
        int total_input_tokens
        int total_output_tokens
        int grand_total_tokens
        float total_cost_usd
        float avg_response_time
        json top_intents
        json top_specialities
        json performance_trends
        json user_engagement
        datetime created_at
        datetime updated_at
    }
    
    GLOBAL_COUNTERS {
        int id PK
        string counter_name UK
        bigint counter_value
        json metadata
        datetime last_updated
        datetime created_at
    }
    
    PERFORMANCE_METRICS {
        int id PK
        datetime timestamp
        string metric_type
        float value
        json tags
        string aggregation_period
        datetime created_at
    }
    
    SYSTEM_HEALTH {
        int id PK
        datetime timestamp
        float cpu_usage
        float memory_usage
        float disk_usage
        int active_connections
        float avg_query_time
        json service_status
        datetime created_at
    }
```

### Requêtes de Statistiques Indépendantes

#### 📊 **Statistiques Quotidiennes**
```sql
-- Agrégation quotidienne automatique
INSERT INTO daily_statistics (
    stat_date, total_requests, successful_requests, 
    total_input_tokens, total_output_tokens, total_cost_usd,
    avg_response_time, intent_breakdown
)
SELECT 
    DATE(created_at) as stat_date,
    COUNT(*) as total_requests,
    SUM(CASE WHEN success = true THEN 1 ELSE 0 END) as successful_requests,
    SUM(total_input_tokens) as total_input_tokens,
    SUM(total_output_tokens) as total_output_tokens,
    SUM(total_cost_usd) as total_cost_usd,
    AVG(response_time) as avg_response_time,
    JSON_OBJECT(
        'course_specific', SUM(CASE WHEN strategy_used = 'rag_course' THEN 1 ELSE 0 END),
        'general_info', SUM(CASE WHEN strategy_used = 'rag_general' THEN 1 ELSE 0 END),
        'direct_answer', SUM(CASE WHEN strategy_used = 'direct' THEN 1 ELSE 0 END)
    ) as intent_breakdown
FROM interactions
WHERE DATE(created_at) = CURRENT_DATE - INTERVAL 1 DAY
GROUP BY DATE(created_at);
```

#### 📈 **Métriques de Performance Continue**
```sql
-- Métriques temps réel (toutes les 5 minutes)
INSERT INTO performance_metrics (timestamp, metric_type, value, tags)
VALUES 
    (NOW(), 'response_time_avg', (SELECT AVG(response_time) FROM interactions WHERE created_at > NOW() - INTERVAL 5 MINUTE), '{"period": "5min"}'),
    (NOW(), 'requests_per_minute', (SELECT COUNT(*)/5.0 FROM interactions WHERE created_at > NOW() - INTERVAL 5 MINUTE), '{"period": "5min"}'),
    (NOW(), 'error_rate', (SELECT AVG(CASE WHEN success = false THEN 1.0 ELSE 0.0 END) FROM interactions WHERE created_at > NOW() - INTERVAL 5 MINUTE), '{"period": "5min"}'),
    (NOW(), 'cost_per_hour', (SELECT SUM(total_cost_usd) FROM interactions WHERE created_at > NOW() - INTERVAL 1 HOUR), '{"period": "1hour"}');
```

#### 🎯 **Compteurs Globaux Incrémentaux**
```sql
-- Compteurs qui ne sont jamais supprimés
UPDATE global_counters 
SET 
    counter_value = counter_value + 1,
    last_updated = NOW()
WHERE counter_name = 'total_lifetime_requests';

UPDATE global_counters 
SET 
    counter_value = counter_value + NEW.grand_total_tokens,
    last_updated = NOW()
WHERE counter_name = 'total_lifetime_tokens';

UPDATE global_counters 
SET 
    counter_value = counter_value + NEW.total_cost_usd,
    last_updated = NOW()
WHERE counter_name = 'total_lifetime_cost_usd';
```

### Triggers d'Agrégation Automatique

#### 🔄 **Trigger sur Insertion d'Interaction**
```sql
CREATE OR REPLACE FUNCTION update_statistics()
RETURNS TRIGGER AS $$
BEGIN
    -- Mettre à jour les compteurs globaux
    INSERT INTO global_counters (counter_name, counter_value, last_updated)
    VALUES ('total_lifetime_requests', 1, NOW())
    ON CONFLICT (counter_name) 
    DO UPDATE SET 
        counter_value = global_counters.counter_value + 1,
        last_updated = NOW();
    
    -- Mettre à jour les statistiques du jour
    INSERT INTO daily_statistics (
        stat_date, total_requests, total_input_tokens, 
        total_output_tokens, total_cost_usd
    )
    VALUES (
        DATE(NEW.created_at), 1, NEW.total_input_tokens,
        NEW.total_output_tokens, NEW.total_cost_usd
    )
    ON CONFLICT (stat_date)
    DO UPDATE SET
        total_requests = daily_statistics.total_requests + 1,
        total_input_tokens = daily_statistics.total_input_tokens + NEW.total_input_tokens,
        total_output_tokens = daily_statistics.total_output_tokens + NEW.total_output_tokens,
        total_cost_usd = daily_statistics.total_cost_usd + NEW.total_cost_usd,
        updated_at = NOW();
    
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER interaction_stats_trigger
    AFTER INSERT ON interactions
    FOR EACH ROW
    EXECUTE FUNCTION update_statistics();
```

#### 📅 **Agrégation Mensuelle Automatique**
```sql
-- Job CRON pour agrégation mensuelle (1er de chaque mois)
INSERT INTO monthly_statistics (
    year, month, month_key, total_requests, unique_users,
    total_input_tokens, total_output_tokens, total_cost_usd,
    top_intents, performance_trends
)
SELECT 
    EXTRACT(YEAR FROM stat_date) as year,
    EXTRACT(MONTH FROM stat_date) as month,
    TO_CHAR(stat_date, 'YYYY-MM') as month_key,
    SUM(total_requests) as total_requests,
    COUNT(DISTINCT user_id) as unique_users,
    SUM(total_input_tokens) as total_input_tokens,
    SUM(total_output_tokens) as total_output_tokens,
    SUM(total_cost_usd) as total_cost_usd,
    JSON_AGG(intent_breakdown) as top_intents,
    JSON_OBJECT(
        'avg_response_time', AVG(avg_response_time),
        'peak_requests_day', MAX(total_requests),
        'cost_trend', ARRAY_AGG(total_cost_usd ORDER BY stat_date)
    ) as performance_trends
FROM daily_statistics ds
JOIN interactions i ON DATE(i.created_at) = ds.stat_date
WHERE EXTRACT(MONTH FROM stat_date) = EXTRACT(MONTH FROM CURRENT_DATE - INTERVAL 1 MONTH)
AND EXTRACT(YEAR FROM stat_date) = EXTRACT(YEAR FROM CURRENT_DATE - INTERVAL 1 MONTH)
GROUP BY EXTRACT(YEAR FROM stat_date), EXTRACT(MONTH FROM stat_date);
```

### API de Récupération des Statistiques

#### 🔍 **Endpoints de Statistiques Persistantes**
```python
@router.get("/stats/lifetime")
async def get_lifetime_stats():
    """Statistiques globales depuis le début"""
    return {
        "total_requests": get_counter("total_lifetime_requests"),
        "total_tokens": get_counter("total_lifetime_tokens"),
        "total_cost_usd": get_counter("total_lifetime_cost_usd"),
        "system_uptime": get_counter("system_uptime_hours"),
        "first_request_date": get_counter("first_request_date")
    }

@router.get("/stats/daily/{date}")
async def get_daily_stats(date: str):
    """Statistiques d'un jour spécifique"""
    return db.query(DailyStatistics).filter(
        DailyStatistics.stat_date == date
    ).first()

@router.get("/stats/trends/{period}")
async def get_trends(period: str = "30d"):
    """Tendances sur une période"""
    if period == "30d":
        return db.query(DailyStatistics).filter(
            DailyStatistics.stat_date >= date.today() - timedelta(days=30)
        ).all()
    elif period == "12m":
        return db.query(MonthlyStatistics).filter(
            MonthlyStatistics.year >= date.today().year - 1
        ).all()

@router.get("/stats/performance/realtime")
async def get_realtime_performance():
    """Métriques temps réel (dernières 24h)"""
    return db.query(PerformanceMetrics).filter(
        PerformanceMetrics.timestamp >= datetime.now() - timedelta(hours=24)
    ).all()
```

### Stratégie de Rétention

#### 📋 **Politique de Conservation**
```yaml
Conservation des Données:
  interactions_individuelles: 90 jours
  daily_statistics: 2 ans  
  monthly_statistics: 10 ans
  global_counters: permanent
  performance_metrics: 6 mois
  system_health: 1 an
```

#### 🧹 **Job de Nettoyage Intelligent**
```sql
-- Suppression des interactions anciennes MAIS préservation des stats
BEGIN;
  -- Sauvegarder les stats avant suppression
  CALL aggregate_final_stats_before_deletion('2024-01-01');
  
  -- Supprimer les interactions anciennes
  DELETE FROM interactions 
  WHERE created_at < CURRENT_DATE - INTERVAL 90 DAY;
  
  -- Vérifier que les stats sont toujours cohérentes
  CALL validate_statistics_integrity();
COMMIT;
```

Cette architecture garantit que **même si toutes les conversations sont supprimées**, vous conservez :

- ✅ **Métriques de performance historiques**
- ✅ **Tendances d'utilisation**  
- ✅ **Coûts et tokens accumulés**
- ✅ **Patterns d'intentions**
- ✅ **Santé système dans le temps**

## 🛠️ Technologies Utilisées

| Composant | Technologie | Version |
|-----------|-------------|---------|
| Backend | FastAPI | 0.104+ |
| Frontend | React | 18+ |
| Base de données | PostgreSQL | 15+ |
| Vectorielle | Chroma/Pinecone | Latest |
| LLM | OpenAI | gpt-4o-mini |
| Container | Docker | 24+ |


## 📚 Documentation Technique

- [API Reference](API-Reference)
- [Modèles de Données](Data-Models)
- [Guides de Développement](Development-Guide)
- [Tests](Tests)