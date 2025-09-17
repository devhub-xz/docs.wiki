```
sequenceDiagram
    participant User as Customer
    participant Web as Web App
    participant API as Case API
    participant DB as Database
    participant Jobs as Background Jobs
    participant Email as SendGrid

    User->>Web: Create relocation case
    Web->>API: POST /api/cases
    API->>DB: Save case data
    API->>Jobs: Queue welcome email
    API->>Web: Return success
    Web->>User: Show confirmation
    
    Jobs->>Email: Send welcome email
    Email-->>User: Email delivered
```