# Issue Ticketing Workflow: Team Routing, SLA Tracking & Session Reminders

**Workflow design | Google Sheets | 2025 | Co-designed at iSchool (EdTech)**

A ticketing workflow that gives every session issue a category, sends it to the right team with a priority and a deadline, and measures how fast each team resolves it.

> **Note:** This is a demo rebuilt with made-up data. It shows how the real system was designed and built; no client or employer data is included.

## The problem it solved

- Session issues came in through many Slack channels with no clear owner.
- The same issue could be handled twice or not at all.
- There was no way to measure response and resolution times.

## What's inside

| Tab / File | What it holds |
|---|---|
| Team_Dashboard | Tickets, open tickets, SLA met % and average resolution per team |
| Routing_Rules | Each issue category with its team, priority and SLA in hours |
| Tickets | The ticket log with automatic routing and SLA result |
| Session_Reminders | A reminder message per instructor session and whether it was sent |

## How I built it

| Step | What I did | Tools |
|---|---|---|
| 1 | Listed the common session issues and grouped them into fixed categories | Process mapping |
| 2 | Wrote routing rules: which team owns each category, its priority and its SLA | Google Sheets lookup table |
| 3 | Built the ticket log so the team and priority fill in by themselves from the category | VLOOKUP, dropdowns |
| 4 | Calculated resolution time and marked each closed ticket SLA Met or Breached | Date-time formulas, IF |
| 5 | Built a dashboard per team: open tickets, SLA met % and average resolution time | COUNTIFS, AVERAGEIF |
| 6 | Consolidated the issue channels in Slack into a few team channels | Slack |
| 7 | Added an instructor session dashboard that prepares a reminder for each session, sent on WhatsApp | Google Sheets, WhatsApp |
| 8 | Presented the workflow to the technical team and worked with them through rollout | Presentation, follow-up |

## Result

- Every issue has one owner and a deadline.
- Breached tickets show in red, so late work is visible at once.
- Each team's performance can be measured week by week.

## Key formulas

```
Assigned team       =VLOOKUP(D2,Routing_Rules!$A:$D,2,FALSE)
Resolution (hours)  =IF(I2="","",ROUND((I2-B2)*24,2))
SLA result          =IF(J2="","Pending",IF(J2<=G2,"Met","Breached"))
```

## Workflow

```mermaid
flowchart LR
    A[Issue reported] --> B[Ticket logged with category]
    B --> C{Routing rules}
    C --> D[Moderation]
    C --> E[Operations]
    C --> F[Customer Support]
    D --> G[Resolve and close]
    E --> G
    F --> G
    G --> H[Resolution time and SLA result]
    H --> I[Team dashboard]
```

## Tools used

Google Sheets, VLOOKUP, COUNTIFS / AVERAGEIF, Data validation dropdowns, Conditional formatting, Slack, WhatsApp

## Try the sample

Download [`sample/ticketing_workflow_sample.xlsx`](sample/ticketing_workflow_sample.xlsx): 60 tickets, 7 categories, 3 teams, 20 sessions.

## Skill this project added

Designing a process, not only a sheet: categories, routing rules, SLAs and clear team ownership.
