# Ticketing Workflow & Session Dashboard

**Workflow design | Google Sheets | 2025 | Co-designed at iSchool (EdTech)**

> This repository is a demo rebuilt with made-up sample data. It shows the design and logic of the real project; no client or employer data is included.

## The problem
Session issues came in through many Slack channels with no clear owner. The same issue could be handled twice or not at all, and there was no way to measure response times.

## What the workflow does
- Every issue gets a **ticket** with a category from a fixed list.
- **Routing rules** assign each category to the right team (Moderation, Operations or Customer Support), with a priority and an SLA in hours.
- Resolution time and **SLA met / breached** are calculated automatically when a ticket is closed.
- A **team dashboard** shows open tickets, SLA performance and average resolution time per team.
- Issue channels were **consolidated into a few team channels**, so each team sees only its own tickets.
- An **instructor session dashboard** prepares a reminder for each instructor before their session, sent to them on WhatsApp.

## Workflow
```mermaid
flowchart LR
    A[Issue reported] --> B[Ticket logged with category]
    B --> C{Routing rules}
    C -->|Session link, student cannot join, recording| D[Moderation]
    C -->|Instructor absent, schedule change| E[Operations]
    C -->|Billing, quality complaint| F[Customer Support]
    D --> G[Resolve and close]
    E --> G
    F --> G
    G --> H[Resolution time and SLA result]
    H --> I[Team dashboard]
```

## Sheet structure
| Tab | Purpose |
|---|---|
| Team_Dashboard | Tickets, open, SLA met %, average resolution per team |
| Routing_Rules | Category to team, priority and SLA |
| Tickets | Ticket log with automatic routing and SLA result |
| Session_Reminders | Reminder message per session and whether it was sent |

## Key formulas
```
Assigned team       =VLOOKUP(D2,Routing_Rules!$A:$D,2,FALSE)
Resolution (hours)  =IF(I2="","",ROUND((I2-B2)*24,2))
SLA result          =IF(J2="","Pending",IF(J2<=G2,"Met","Breached"))
SLA met %           =IF(D2+E2=0,0,D2/(D2+E2))
Reminder message    ="Reminder: your session for "&C2&" starts at "&TEXT(D2,"hh:mm")&"."
```
Dropdowns keep categories and statuses consistent; breached tickets are highlighted in red.

## Sample file
[`sample/ticketing_workflow_sample.xlsx`](sample/ticketing_workflow_sample.xlsx): 60 tickets, 7 categories, 3 teams, 20 sessions.

## Skill this project added
Designing a process, not only a sheet: issue classification, routing rules, SLAs and team ownership, then working with the technical team to put it in place.
