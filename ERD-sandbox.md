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

```mermaid
---
title: Collections Entities - Product Model
---
erDiagram
    CURRICULUM ||--|{ COURSE : "has"
    COURSE ||--|{ MODULE : "has"
    COURSE ||--o{ RESOURCE: "has"
    MODULE ||--|{ TOPIC : "has"
    MODULE ||--o{ RESOURCE: "has"
    TOPIC ||--|{ LESSON : "has"
    TOPIC ||--o{ RESOURCE: "has"
    LESSON ||--o{ RESOURCE: "has"
    LICENSE-POLICY o|--|| CURRICULUM: "applies to"
    LICENSE-POLICY o|--|| COURSE: "applies to"
    LICENSE-POLICY o|--|| MODULE: "applies to"
    LICENSE-POLICY o|--|| TOPIC: "applies to"
    LICENSE-POLICY o|--|| LESSON: "applies to"
```