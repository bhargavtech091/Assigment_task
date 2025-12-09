# Task 1 — Omnichannel Lead Nurturing Workflow

Mermaid flowchart for diagrams.net:

```mermaid
flowchart TD
  A[Start — Day 0: Signup] --> B[Send Welcome via WhatsApp, SMS, Email]
  B --> C[Day 1: Check profile completion]
  C -- Complete --> D[Exit workflow; send Congratulatory message]
  C -- Incomplete --> E[Day 1–3: Reminder Loop]

  subgraph ReminderLoop[Reminder Loop (repeat up to 3 days)]
    direction TB
    E --> F[Send WhatsApp reminder]
    F -- Delivered --> G[Wait 24 hours -> Recheck profile]
    F -- Failed --> H[Send SMS backup immediately]
    H --> G
    G -- Complete --> D
    G -- Incomplete --> I{Has 3 days passed?}
    I -- No --> F
    I -- Yes --> J[After Day 3: Send final reminder via Email]
    J --> K[End]
  end

  D --> K
  K[End]
```
