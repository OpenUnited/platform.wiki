```mermaid
erDiagram
    Product ||--o{ ProductTree : has
    Product ||--o{ ProductArea : contains
    Product ||--o{ Initiative : has
    Product ||--o{ Idea : has
    Product ||--o{ Bug : has
    Product ||--o{ ContributorGuide : has
    Product ||--o{ ProductContributorAgreementTemplate : has

    ProductTree ||--o{ ProductArea : contains

    Initiative ||--o{ Challenge : contains

    Challenge ||--o{ Bounty : has
    Challenge ||--o{ ChallengeDependency : has
    Challenge ||--o{ ProductChallenge : has

    Idea ||--o{ IdeaVote : has

    ProductContributorAgreementTemplate ||--o{ ProductContributorAgreement : has

    FileAttachment }o--|| Challenge : attached_to
    FileAttachment }o--|| Product : attached_to
    FileAttachment }o--|| Bounty : attached_to

    Challenge }o--|| ProductArea : belongs_to
    Challenge }o--|| ContributorGuide : has

    Product ||--o{ ProductChallenge : has
```