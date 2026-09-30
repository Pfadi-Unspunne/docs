# Database
## Conseptual Model
``` mermaid
erDiagram
   Parent }o--o{ Participant : is-parent-of
    Participant ||--o{ Level : belongs-to
    Leader }o--|| Activity : creates
    Leader ||--o{ Level : belongs-to
    Activity ||--o{ Level : targets

    
    Participant {
      string id
      dateTime createdAt
      dateTime updatedAt
    
      string name
      string lastName
      string scoutsName
      string email
    }
    
    Leader {
      string id
      dateTime createdAt
      dateTime updatedAt
    
      string name
      string lastName
      string scoutsName
      string email
    }
    
    Activity {
        string id
        dateTime createdAt
        dateTime updatedAt
        
        string name
        string description
        dateTime startDate
        dateTime endDate
    }

    Parent{
        string id
        dateTime createdAt
        dateTime updatedAt
        
        string name
        string lastName
        string email
    }

    Level {
        string id
        dateTime createdAt
        dateTime updatedAt

        string name
    }
```

## Logical Model
![Logical Model](./logical_model.png)
