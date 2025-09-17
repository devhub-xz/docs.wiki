```
graph TB
    %% User Interfaces
    WebApp[Web Application<br/>Customer Portal<br/>Next.js + React]
    PartnerApp[Partner Dashboard<br/>Task Management<br/>React SPA]
    MobileApp[Mobile App<br/>Document Upload<br/>React Native]
    
    %% Entry Point
    CloudFlare[Cloudflare<br/>DNS + CDN + Security<br/>DDoS Protection]
    
    %% Application Layer
    LoadBalancer[Load Balancer<br/>NGINX<br/>SSL Termination]
    
    %% Core API Services
    subgraph "Backend Services (Docker Containers)"
        AuthAPI[Authentication Service<br/>User login, JWT tokens<br/>Node.js + Express]
        CaseAPI[Case Management API<br/>Relocation cases & tasks<br/>Node.js + Express]
        PartnerAPI[Partner API<br/>Partner matching & communication<br/>Node.js + Express]
        PaymentAPI[Payment API<br/>Billing & invoices<br/>Node.js + Express]
        FileAPI[File Upload API<br/>Document processing<br/>Node.js + Multer]
        AIMatchingAPI[Country Matching<br/>ML recommendations<br/>Python + FastAPI]
    end
    
    %% Message Processing
    BackgroundJobs[Background Job Processor<br/>Email sending, file processing<br/>Redis Queue + Bull]
    
    %% Data Storage
    subgraph "Data Layer"
        MainDB[(Main Database<br/>PostgreSQL 14<br/>All business data)]
        Redis[(Redis<br/>Session storage<br/>Job queue<br/>API caching)]
        FileStorage[File Storage<br/>AWS S3<br/>Documents & images]
    end
    
    %% External Services
    subgraph "Third Party Services"
        StripeAPI[Stripe<br/>Payment processing]
        SendGridAPI[SendGrid<br/>Email delivery]
        TwilioAPI[Twilio<br/>SMS notifications]
        GoogleMapsAPI[Google Maps<br/>Location services]
    end
    
    %% Monitoring (Simplified)
    subgraph "Monitoring & Logging"
        LoggingService[Centralized Logging<br/>Winston + Elasticsearch<br/>Error tracking]
        MetricsService[Application Metrics<br/>Prometheus + Grafana<br/>System health]
    end
    
    %% Infrastructure
    subgraph "Infrastructure (AWS/DigitalOcean)"
        WebServers[Web Servers<br/>2x Application Instances<br/>Auto-scaling enabled]
        DatabaseServer[Database Server<br/>PostgreSQL with daily backups<br/>Read replica for reports]
        RedisServer[Redis Server<br/>Managed Redis instance<br/>High availability]
    end

    %% User Flows
    WebApp --> CloudFlare
    PartnerApp --> CloudFlare
    MobileApp --> CloudFlare
    CloudFlare --> LoadBalancer
    
    %% API Routing
    LoadBalancer --> AuthAPI
    LoadBalancer --> CaseAPI
    LoadBalancer --> PartnerAPI
    LoadBalancer --> PaymentAPI
    LoadBalancer --> FileAPI
    LoadBalancer --> AIMatchingAPI
    
    %% Service Dependencies
    CaseAPI --> MainDB
    AuthAPI --> MainDB
    PartnerAPI --> MainDB
    PaymentAPI --> MainDB
    FileAPI --> FileStorage
    AIMatchingAPI --> MainDB
    
    %% Caching
    AuthAPI --> Redis
    CaseAPI --> Redis
    PartnerAPI --> Redis
    
    %% Background Processing
    CaseAPI --> BackgroundJobs
    PaymentAPI --> BackgroundJobs
    FileAPI --> BackgroundJobs
    BackgroundJobs --> Redis
    
    %% External Integrations
    PaymentAPI --> StripeAPI
    BackgroundJobs --> SendGridAPI
    BackgroundJobs --> TwilioAPI
    CaseAPI --> GoogleMapsAPI
    
    %% Monitoring
    AuthAPI -.-> LoggingService
    CaseAPI -.-> LoggingService
    PartnerAPI -.-> LoggingService
    PaymentAPI -.-> LoggingService
    
    WebServers -.-> MetricsService
    DatabaseServer -.-> MetricsService
    RedisServer -.-> MetricsService
    
    %% Infrastructure Connections
    AuthAPI --> WebServers
    CaseAPI --> WebServers
    PartnerAPI --> WebServers
    PaymentAPI --> WebServers
    FileAPI --> WebServers
    AIMatchingAPI --> WebServers
    
    MainDB --> DatabaseServer
    Redis --> RedisServer

    %% Styling for clarity
    classDef userInterface fill:#E3F2FD,stroke:#1976D2,stroke-width:2px
    classDef apiService fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    classDef dataStore fill:#E8F5E8,stroke:#388E3C,stroke-width:2px
    classDef external fill:#FFEBEE,stroke:#D32F2F,stroke-width:2px
    classDef infrastructure fill:#FFF3E0,stroke:#F57C00,stroke-width:2px
    classDef monitoring fill:#E0F2F1,stroke:#00796B,stroke-width:2px

    class WebApp,PartnerApp,MobileApp userInterface
    class AuthAPI,CaseAPI,PartnerAPI,PaymentAPI,FileAPI,AIMatchingAPI apiService
    class MainDB,Redis,FileStorage dataStore
    class StripeAPI,SendGridAPI,TwilioAPI,GoogleMapsAPI external
    class CloudFlare,LoadBalancer,WebServers,DatabaseServer,RedisServer,BackgroundJobs infrastructure
    class LoggingService,MetricsService monitoring
```