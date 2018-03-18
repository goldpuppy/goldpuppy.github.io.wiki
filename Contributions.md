![plantuml](https://www.planttext.com/plantuml/png/X95D3i8W48Ntd8AbB8WtCAqrkd6ZfWTePJJ4EX1-kl9cBZoILn2Qs9JQs0q9Cz-yDm_UprTcNMMSlpU450gTaRLtob3kDN-iQ6d1aAAHW2ufdRm6qqex8WzvSYNnf9olw6AlhX9PCXVBkTP6jK2NTDseywqROxrX93PmaGYqtqqgf4VVW6MTsr1aoB0qJSHA5612MXIJQZzyOQ1oOzN_dj_kJeRM5a3KLGWLFAQncOt6ZpM3amnGX8_y2300)

```plantuml
@startuml

Contributor -up-|> User
Client -up-|> User
Supervisor -up-|> User
QA -up-|> User

User --> (Login)
Supervisor --> (Approve / Block User)
Client --> (Define Contribution Rules)
QA --> (Approve Contribution)
Contributor --> (Understand Contribution Rules)
Contributor --> (Create Contribution)
QA --> (Approve Contribution)
QA --> (Give Feedback on Contribution)
QA --> (Understand Contribution Rules)
Supervisor --> (Understand Contribution Rules)

@enduml
```