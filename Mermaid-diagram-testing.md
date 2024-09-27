```mermaid
---
title: Standards Entities - Product Model
---
erDiagram
    STANDARD-SET ||--|{ STANDARD : "is a grouping of"
    STANDARD ||--o{ STANDARD : "has parent"
    STANDARD-SET {
        uuid id PK
        string name
        string displayName
        int publicationYear
        string publication
        string educationAuthoritySource
        string subject
    }
    STANDARD {
        uuid id PK
        string displayDescription
        string code
        string longCode
        string[] grades
        string[] categories
        uuid parentId FK
    }
```