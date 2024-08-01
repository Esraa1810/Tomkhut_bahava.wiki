# Architecture
![Alt text](https://raw.githubusercontent.com/Esraa1810/Tomkhut_bahava/main/Architecture1.jpg.png)

# Design
```mermaid
classDiagram
    class User {
        +String id
        +String fullName
        +String email
        +String gender
        +Date dateOfBirth
        +DateTime createdAt
        +String phoneNum
        +String role
        +String status
    }

    class Messages {
        +String id
        +String senderId
        +String receivedId
        +String message
        +Timestamp time
        +String status
    }

    class Updates {
        +String id
        +Timestamp date
        +String message
    }

    class Girls {
        +String id
        +String name
        +Date dateOfBirth
        +String location
        +String status
        +Timestamp createdAt
        +String phoneNumber
        +String accompanyingFramework
        +String workInTheFramework
        +String typeOfHelp
        +String details
    }

    class Volunteers {
        +String id
        +String name
        +String email
        +String phone
        +String areaOfServiceAvailable
        +Timestamp createdAt
        +String languages
        +String religion
        +Boolean religious
    }

    class AccompanyingFramework {
        +String id
        +String name
        +String location
        +Array~String~ branches
    }

    class Branches {
        +String id
        +String frameworkId
        +String name
        +String location
        +String country
        +Array~String~ workers
    }

    class Documentation {
        +String id
        +String girlId
        +String volunteerId
        +String type
        +String content
        +Timestamp createdAt
    }

    class Documents {
        +String id
        +String name
        +String type
        +String url
        +Timestamp createdAt
    }

    class HelpRecords {
        +String id
        +String girlId
        +String volunteerId
        +Timestamp startDate
        +Timestamp endDate
        +String helpGiven
        +String comments
    }

    class JoinForms {
        +String id
        +String girlId
        +String volunteerId
        +String formType
        +String details
        +Timestamp createdAt
    }

    class Notifications {
        +String id
        +String userId
        +String message
        +Boolean read
        +Timestamp time
    }

    class PhoneNumber {
        +String id
        +String userId
        +String number
        +Boolean verified
    }

    class Workers {
        +String id
        +String name
        +String role
        +String phone
        +String email
        +String country
        +String details
    }

    Framework --> Branches : has
    Branches --> Workers : has
    Girls --> HelpRecords : has
    Volunteers --> HelpRecords : has
    User --> Messages : sends/receives
    User --> Notifications : receives
    Girls --> Documentation : has
    Volunteers --> Documentation : has

