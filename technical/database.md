# Database
## Conseptual Model
``` mermaid
erDiagram
    Person ||--o| Participant : is
    Person ||--o| Parent : is
    Person ||--o| Leader : is
    Person ||--o| User : has
    Parent }o--o{ Participant : is-parent-of
    Participant }o--|| Level : belongs-to
    Leader }o--|| Level : belongs-to
    Leader ||--o{ Activity : creates
    Activity }o--o| Level : targets
    Activity ||--o{ Registration : has
    Participant ||--o{ Registration : has
    Filter }o--o{ Participant : contains

    Person {
      string id
      dateTime createdAt
      dateTime updatedAt

      string name
      string lastName
      string email
    }

    User {
      string id
      dateTime createdAt
      dateTime updatedAt

      string username
      string password
      Role role
    }

    Participant {
      string id
      dateTime createdAt
      dateTime updatedAt

      string scoutsName
    }

    Leader {
      string id
      dateTime createdAt
      dateTime updatedAt

      string scoutsName
      dateTime deletedAt
    }

    Parent {
        string id
        dateTime createdAt
        dateTime updatedAt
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

    Registration {
        string id
        dateTime createdAt
        dateTime updatedAt

        boolean registerd
        string comment
    }

    Level {
        string id
        dateTime createdAt
        dateTime updatedAt

        string name
    }

    Filter {
        string id
        dateTime createdAt
        dateTime updatedAt

        string name
    }
```

`Registration` is stored in the table `Activity_Participant`. `registerd` is
empty as long as the parents have not responded. `Role` is either `ADMIN` or
`USER`.

## Logical Model
![Logical Model](./logical_model.png)
