# ResolveAI

**An IT support ticketing app built with Mendix and an AI coding agent.**

![Mendix](https://img.shields.io/badge/Mendix-Studio%20Pro%2011.12.9%20LTS-0F1B3D)
![Claude Code](https://img.shields.io/badge/Built%20with-Claude%20Code-D97757)
![MCP](https://img.shields.io/badge/MCP-Studio%20Pro%20MCP%20Server-22C3A6)

![ResolveAI dashboard with ticket counts, SLA status and charts](docs/screenshots/04-dashboard.png)

> The AI in this project is in the **development process**: a coding agent built the app under human review. AI features inside the app are on the [roadmap](#roadmap).

## Features

**Requester**
- Submit tickets and follow their status, priority and expected resolution date
- Reply to the support team with comments; a reply moves a waiting ticket back to *In Progress*
- Search published knowledge base articles and see the articles linked to a ticket

**Agent**
- Triage, assign and resolve tickets; filter by status and priority
- Add public comments or internal notes that requesters cannot see
- Write knowledge base articles, link them to tickets, or create one from a resolved ticket
- Spot late tickets with the *Overdue* badge and follow the workload on the dashboard

**Admin**
- Manage categories and keyword-based routing rules
- Load sample data with one click; existing records are skipped, so it is safe to run again
- Everything an agent can do

## Screenshots

| | |
|---|---|
| **Sign in**<br>![Sign-in page](docs/screenshots/01-login.png) | **New ticket**<br>![New ticket pop-up](docs/screenshots/02-new-ticket.png) |
| **Knowledge base article**<br>![Knowledge base article](docs/screenshots/03-knowledge-base.png) | **Ticket list with SLA status**<br>![Ticket list with status, priority and overdue badges](docs/screenshots/05-tickets.png) |
| **Agent view**<br>![Ticket form for agents](docs/screenshots/06-agent-edit.png) | **Ticket detail for the requester**<br>![Ticket detail with comments](docs/screenshots/07-ticket-detail.png) |
| **Resolved ticket**<br>![Resolved ticket with resolution and linked article](docs/screenshots/08-resolved.png) | **Routing rules**<br>![Routing rules list](docs/screenshots/09-routing-rules.png) |

## How it was built

The app was built in **Mendix Studio Pro 11.12.9 LTS (macOS beta)** with **Claude Code**, which reads and changes the Mendix model through the **Studio Pro MCP Server**.

Each version followed the same loop:

```mermaid
flowchart LR
    A[Plan] --> B[Human approval] --> C[Apply via MCP] --> D[ped_check_errors] --> E[Human testing] --> F[Git commit]
    E -- issues --> A
```

`ped_check_errors` is the MCP tool that checks changed documents for model errors.

**Human in the loop.** The MCP tools could not do these steps, so they were done by hand in Studio Pro:
- App Security and Module Security: user roles, module roles and demo users
- Allowed roles on pages
- Renaming enumeration values
- Moving new pages into their folders

Plan approval, testing in the browser and commits also stayed with a human.

The agent's working rules, known MCP limits and UI conventions are in [CLAUDE.md](CLAUDE.md) (in Turkish).

## Architecture

### Domain model

Five persistent entities, three enumerations (`TicketStatus`, `TicketPriority`, `TicketChannel`) and seven associations.

```mermaid
erDiagram
    Ticket }o--o| Category : Ticket_Category
    Ticket }o--o| Account : Ticket_Requester
    Ticket }o--o| Account : Ticket_Assignee
    Ticket }o--o{ KnowledgeArticle : Ticket_KnowledgeArticle
    TicketComment }o--o| Ticket : TicketComment_Ticket
    KnowledgeArticle }o--o| Category : KnowledgeArticle_Category
    RoutingRule }o--o| Category : RoutingRule_Category
```

`Account` comes from the Administration module. `DashboardStats` and `DashboardItem` are non-persistable and only carry dashboard data.

### Module and folders

All custom logic is in the `TicketManagement` module, with one folder per entity or feature:

```text
TicketManagement
├── Ticket             Actions, Constants, Enum, Pages
├── TicketComment      Actions, Pages
├── KnowledgeArticle   Actions, Pages
├── Category           Pages
├── RoutingRule        Actions, Pages
├── Dashboard          Actions, Pages
└── SampleData         Actions
```

### Security

Three module roles with entity access rules; XPath constraints limit what requesters can read:

| Data | Requester | Agent | Admin |
|---|---|---|---|
| Tickets | Own tickets only | All | All |
| Comments | Public comments on own tickets | All, including internal notes | All, including internal notes |
| Knowledge articles | Published only, read-only | Create and edit | Full access |
| Categories | Active only, read-only | Read-only | Full access |
| Routing rules | No access | Read-only | Full access |

### Routing and SLA

1. A new ticket's title and description are checked against the active routing rules in sort order. The first rule whose keyword matches wins.
2. The rule fills in the category if it is empty. It also sets the priority on tickets submitted through the portal; on tickets created by an agent, the agent's priority is kept.
3. The due date is set from the priority. The hours are constants, so they can be changed without touching the logic:

| Critical | High | Medium | Low |
|---|---|---|---|
| 4 h | 8 h | 24 h | 72 h |

Open tickets past their due date are marked *Overdue*. SLA time runs on calendar hours, not business hours.

### Theme

Custom styling is in [`theme/web`](theme/web), so Marketplace modules stay untouched and can be updated. Brand tokens (`--rai-*`) are in `custom-variables.scss`, component styles in `_rai-*.scss` partials.

## Run locally

1. Install **Mendix Studio Pro 11.12.9**.
2. Clone the repository:
   ```bash
   git clone https://github.com/mehmetnuriaydin/ResolveAI.git
   ```
3. Open `ResolveAI.mpr` in Studio Pro and choose **Run Locally**.
4. Open the app and sign in with a demo user. Passwords are in Studio Pro under **App Security → Demo users**.

   | User | Role |
   |---|---|
   | `demo_requester` | Requester |
   | `demo_agent` | Agent |
   | `demo_admin` | Admin |

5. As `demo_admin`, go to **Categories → Load sample data**.

## Roadmap

- **AI ticket analysis:** suggest a category, priority and summary when a ticket is submitted
- **AI solution suggestions:** propose matching knowledge base articles and a draft reply for the agent to review
- Email notifications for replies and status changes
- SLA based on business hours
- Automated tests

## Note

This is a portfolio project. All data is sample data; it contains no real company data.
