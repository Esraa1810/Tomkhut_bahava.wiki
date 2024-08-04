# Architecture
![Alt text](https://raw.githubusercontent.com/Esraa1810/Tomkhut_bahava/main/Architecture1.jpg.png)

# Design
```mermaid
classDiagram
    class Admins {
        +String Name
        +String email
        +DateTime createdAt
        +String phoneNumber
        +Boolean passwordChanged
    }

    class Messages {
        +String message
        +String senderId
        +String receivedId
        +String senderName
        +Timestamp time
        +String status
    }

    class Girls {
        +String fisrtname
        +String fosterFamily
        +Date birthDate
        +String city
        +String phoneNumber
        +String languages
        +String religion
        +String girlRole
    }

    class Volunteer {
        +String firstname
        +String lastname
        +String email
        +String phoneNumber
        +String id
        +Timestamp createdAt
        +String languages
        +Boolean religious
        +String profession
        +String Able
        +String city
        +String comments
        +String BirthDate


    }

    class Framework {
        +String name
        +Boolean check
        
    }

    class Branches {
        +String branchCity
        +String contacts
        +String frameWorkName
    }

    class Documentation {
        +String girlPhoneNumber
        +String mentionToAdmin
        +Timestamp createdAt
    }

    class Documents {
        +String girlPhoneNumber
        +String name
        +String type
        +String URL
        +String size
        +Timestamp createdAt
    }

    class HelpRecords {
        +String additionalDetails
        +String age
        +String birthNum
         +String branch
        +String contactWithWorker
        +String frameWork
        +String hospital
        +int pregnancyNum
        +Timestamp dueDate
        +Timestamp endDate
        +String supportType
        +String volunteers
        +String workers

    }

    class JoinForms {
        +String id
        +String birthdate
        +String city
        +String comments
        +String email
        +String firstname
        +String lastname
        +String phoneNumber
        +String religious
        +Timestamp createdAt
    }

    class Notifications {
        +String recipientid
        +String senderId
        +String message
        +Boolean read
        +Timestamp time
    }

    class Workers {
        +String name
        +String role
        +String phone
        +String email
    }

    Framework --> Branches : has
    Branches --> Workers : has
    Girls --> HelpRecords : has
    Volunteer --> HelpRecords : has
    Admins --> Messages : sends/receives
    Admins --> Notifications : receives
    Girls --> Documentation : has
    Girls --> Documents : has

