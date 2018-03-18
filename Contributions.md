![plantuml](https://www.planttext.com/plantuml/png/d5LBJiCm4Dtd51QhPX6GMAEg9GM4r28ez01kCWIhYHqvTWjIRyQ28t45nWc4kh4JmSPI_DwR6Syld-yVaqfHgNIH1q4ik99ihPMG9D9bj1-JLGKoY7C6N3cleeZ4eYWqP-ejUDGbo2shZkGFK-lJ72WSaz5SP8o7binSJyjIYYsGCtAPYsHJgy9VZyYOmJFZGDfucU1agNEeGliDXXjBeChcXdL8XwxSw0r3w1eWNLCC0ttODBSQfUZK9dO9Avw2nCpprFcA0RpZuo-wcKXqOLBvNmEtN84i9NWizCArWIkUYDHTlXxCIE-bo2Gj2coZVYOss-Y7p7X6dcYrGUkTAmVLhfsjcK75Cjuj-3UdWJ4ufwfnUB6lwx-OamM6d-S7qM6ZavZYqI9DligSSgNWLIMY20Cki9rFT6M4BNAA486KOTkV45gHk_EWaU5WrqRCHQzzG_HJCgPUz9his8PvMIQHpdTvSz5DlYl1n_FJP71GDImRd5Bdxd3mXXQ5Vrzv9xdTgZLZ2Li6Ey_2EoIwLb8xMpx_FTQzcZv74-2f-Q5y2J00)

```plantuml
@startuml

Contributor -up-|> User
Client -up-|> User
Client --- Community
Supervisor -up-|> User
QA -up-|> User
User --> (Login)
Supervisor --> (Approve / Block User)
Client --> (Define Contribution Rules)
Contributor --> (Create Contribution)
QA --> (Approve Contribution)
QA --> (Give Feedback on Contribution)
(Approve Contribution) -- (Contribution)
(Contribution) -- (Understand Contribution Rules)
(Understand Contribution Rules) -- (Contribution Rules)
(Understand Contribution Rules) -- (Document Contribution Rules)
(Understand Contribution Rules) -- (Interpret Contribution Rules)
(Interpret Contribution Rules) -- (Encode Contribution Rules)
(Encode Contribution Rules) -- Programmer
(Encode Contribution Rules) --|> (Programming Task)
(Programming Task) --|> (Programming Contribution)

(Programming Design Contribution) -- ProgramDesigner

(Programming Design Task) <|-- (UML Modelling Task)
(Use Case Modelling) -- (planttextcom)
note "using planttext.com editor" as N2
(plantuml) -- N2
(Use Case Modelling) -- (plantuml)
(Use Case Modelling) -- (github wiki)
(Use Case Modelling) --|> (UML Modelling Task)
(Programming Design Task) --|> (Programming Design Contribution)
(Contribution) <|-- (Programming Design Contribution)

(Contribution) <|-- (Programming Contribution)
(Contribution) -- (Create Contribution)
(Contribution) -- (Give Feedback on Contribution)
(Define Contribution Rules) -- (Contribution Rules)
Community -- (Review Contribution Rules)
Community -- (Approve Contribution Rules)
(Contribution Rules) -- (Review Contribution Rules)
(Contribution Rules) -- (Approve Contribution Rules)
@enduml

```