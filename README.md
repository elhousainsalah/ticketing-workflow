<p align="center"><img src="assets/banner.svg" alt="Issue Ticketing Workflow: Team Routing, SLA Tracking & Session Reminders" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets"> <img src="https://img.shields.io/badge/Slack-4A154B?style=for-the-badge" alt="Slack"> <img src="https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"> <img src="https://img.shields.io/badge/2025-13807A?style=for-the-badge" alt="2025"> <img src="https://img.shields.io/badge/Demo%20data-6E7781?style=for-the-badge" alt="Demo data"></p>

# Issue Ticketing Workflow: Team Routing, SLA Tracking & Session Reminders

**Workflow design | Google Sheets | 2025 | Co-designed at iSchool (EdTech)**

A ticketing workflow that gives every session issue a category, sends it to the right team with a priority and a deadline, and measures how fast each team resolves it.

> [!NOTE]
> This is a demo rebuilt with **made-up data**. It shows how the real system was designed and built; no client or employer data is included.

> [!TIP]
> **Live dashboards:** [Sample dashboard](https://elhousainsalah.github.io/p/ticketing/) · [Try it yourself](https://elhousainsalah.github.io/p/ticketing/try.html) · [Google Sheet](https://docs.google.com/spreadsheets/d/1XKs-9JHJ9GdTDKCGoAJkdEBPuYZKzsDWjCwyupn3vEM/edit?usp=sharing) · [Make your own copy](https://docs.google.com/spreadsheets/d/1XKs-9JHJ9GdTDKCGoAJkdEBPuYZKzsDWjCwyupn3vEM/copy)

### Real project vs this demo

- **Real project (iSchool):** the ticket section was built into the company's in-house platform (instructor, learner and admin accounts) and routed issues for 500+ instructors and 500K+ learners across 3K+ daily sessions. Slack went from about 1,500 channels, roughly one per instructor, to 6 team channels, one of them shared with Customer Support to follow every ticket until it was solved. Response time became 80% faster (from 5 minutes to 1) with 100% uptime.
- **This demo:** 100 made-up tickets, 10 issue categories, 3 teams and 50 sessions for 10 instructors.

### Project details

| | |
|---|---|
| **Role** | Proposed the centralized workflow as an Operations Specialist, presented it to the technical team, and worked with them through implementation and adoption |
| **Company** | iSchool, an EdTech company teaching coding to children: 500+ instructors, 500K+ learners and 3K+ daily sessions |
| **Timeline** | About a month from the first design to the workflow running with the teams, closed in October 2025 (the date is when the last task was done) |
| **What it covers** | Issues routed to Moderation, Operations and Customer Support, with priority and SLA, plus a dashboard where each instructor sees all their sessions and gets a WhatsApp reminder for every session added |
| **Results** | Slack cut from about 1,500 channels to 6, and 80% faster response (from 5 minutes to 1) with 100% uptime |

## Contents

[Problem](#the-problem) · [Questions](#questions-this-project-answers) · [Answers](#how-each-question-is-answered) · [Results](#results) · [How it works](#how-it-works) · [Preview](#preview) · [Walkthrough](#walkthrough-every-tab-in-order) · [How I built it](#how-i-built-it) · [All formulas](#all-formulas) · [Try it](#try-it-yourself) · [Data](#data) · [Limits](#limits) · [What I learned](#what-i-learned)

## The problem

Session issues for 500+ instructors and 500K+ learners across 3K+ daily sessions arrived through about 1,500 Slack channels, roughly one per instructor. No issue had a clear owner, so some were handled twice, some not at all, and nobody could measure how fast problems were solved.

## Questions this project answers

1. Which team owns each type of issue?
2. How urgent is each issue, and by when must it be solved?
3. Which tickets are still open, and which missed their deadline?
4. How fast does each team resolve its tickets?
5. How do instructors stay on top of every session they teach?

## How each question is answered

### 1. Which team owns each type of issue?

Every issue category is mapped once to one team: Moderation, Operations or Customer Support. When a ticket is logged, the team fills in by itself from the routing rules.

- **Real project:** Slack went from about 1,500 channels to 6 team channels, one of them shared with Customer Support to follow every ticket.
- **This demo:** 10 categories routed to 3 teams.
- **Where in the sheet:** `Routing_Rules` · `Tickets`

### 2. How urgent is each issue, and by when must it be solved?

Each category carries a priority and an SLA in hours, from 30 minutes for an absent instructor (Critical) to 48 hours for a missing recording (Low).

- **This demo:** 1 Critical, 4 High, 4 Medium and 1 Low category.
- **Where in the sheet:** `Routing_Rules`

### 3. Which tickets are still open, and which missed their deadline?

Resolution time is worked out from the open and close times and compared with the SLA, so every ticket shows Met, Breached or Pending, each in its own colour.

- **This demo:** 100 tickets, 19 still open, 49 met the SLA and 32 breached it.
- **Where in the sheet:** `Tickets`

### 4. How fast does each team resolve its tickets?

The dashboard counts tickets, open tickets, SLA met and breached, SLA met % and average resolution hours for each team and for all teams.

- **Real project:** response became 80% faster (from 5 minutes to 1) with 100% uptime.
- **This demo:** SLA met 60% overall, average resolution 7.6 hours, Customer Support best at 67%.
- **Where in the sheet:** `Team_Dashboard`

### 5. How do instructors stay on top of every session they teach?

Each session gets a reminder message built by formula, with a Sent or Not sent status. In the real project, each instructor saw all their sessions on a dashboard and got a WhatsApp reminder for every session added.

- **This demo:** 50 sessions for 10 instructors, 32 reminders sent and 18 still to send.
- **Where in the sheet:** `Session_Reminders`

## Results

- **Slack reduced from about 1,500 channels to 6.**
- **80% faster response (from 5 minutes to 1) with 100% uptime.**

<sub>From my CV: iSchool operations results this workflow was part of.</sub>

## How it works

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

| Tab / File | What it holds |
|---|---|
| Tickets | The ticket log with automatic routing and SLA result |
| Routing_Rules | Each issue category with its team, priority and SLA in hours |
| Session_Reminders | A reminder message per instructor session and whether it was sent |
| Team_Dashboard | Tickets, open tickets, SLA met % and average resolution per team |

## Preview

**Team dashboard: open tickets, SLA met % and average resolution**

<img src="assets/dashboard.png" alt="Team dashboard: open tickets, SLA met % and average resolution" width="100%">

**Ticket log with automatic team, priority, SLA and result**

<img src="assets/tickets.png" alt="Ticket log with automatic team, priority, SLA and result" width="100%">

## Walkthrough: every tab in order

The same order the work is done in. All data is made up.

**1. Tickets**

Every issue logged with who reported it and the category. The team, priority and SLA fill in by themselves from the routing rules, and the SLA result shows Met, Breached or Pending.

<img src="assets/walkthrough/01-tickets.png" alt="1. Tickets" width="100%">

**Issue category dropdown**

The list comes straight from the Routing rules tab, so a new category only has to be added once.

<img src="assets/walkthrough/01b-issue-category-dropdown.png" alt="Issue category dropdown" width="100%">

**2. Routing rules**

Each issue category with its team, priority and SLA in hours.

<img src="assets/walkthrough/02-routing-rules.png" alt="2. Routing rules" width="100%">

**3. Session reminders**

Upcoming sessions with the reminder message built automatically and its status, Sent or Not sent.

<img src="assets/walkthrough/03-session-reminders.png" alt="3. Session reminders" width="100%">

**4. Team dashboard**

Tickets per team, still open, SLA met and breached, SLA met %, and average resolution time.

<img src="assets/walkthrough/04-team-dashboard.png" alt="4. Team dashboard" width="100%">

## How I built it

| Step | What I did | Tools |
|:---:|---|---|
| **1** | Listed the common session issues and grouped them into fixed categories | Process mapping |
| **2** | Wrote routing rules: which team owns each category, its priority and its SLA | Google Sheets lookup table |
| **3** | Built the ticket log so the team and priority fill in by themselves from the category | VLOOKUP, dropdowns |
| **4** | Calculated resolution time and marked each closed ticket SLA Met or Breached | Date-time formulas, IF |
| **5** | Built a dashboard per team: open tickets, SLA met % and average resolution time | COUNTIFS, AVERAGEIF |
| **6** | Consolidated the issue channels in Slack into a few team channels | Slack |
| **7** | Added an instructor session dashboard that prepares a reminder for each session, sent on WhatsApp | Google Sheets, WhatsApp |
| **8** | Presented the workflow to the technical team and worked with them through rollout | Presentation, follow-up |

## All formulas

Every formula in the sheet, in tab order. The same list is in the sheet's `Formulas` tab.

| # | Tab | Column | Header | Formula | What it does |
|:---:|---|:---:|---|---|---|
| 1 | Tickets | E | Assigned Team | `=VLOOKUP(D2,Routing_Rules!$A:$D,2,FALSE)` | Brings the owning team for the issue category from Routing_Rules. |
| 2 | Tickets | F | Priority | `=VLOOKUP(D2,Routing_Rules!$A:$D,3,FALSE)` | Brings the priority for the issue category. |
| 3 | Tickets | G | SLA (hours) | `=VLOOKUP(D2,Routing_Rules!$A:$D,4,FALSE)` | Brings the SLA deadline in hours for the issue category. |
| 4 | Tickets | J | Resolution (hours) | `=IF(I2="","",ROUND((I2-B2)*24,2))` | Close time - open time in hours; blank while the ticket is open. |
| 5 | Tickets | K | SLA Result | `=IF(J2="","Pending",IF(J2<=G2,"Met","Breached"))` | Pending while open, Met if solved within the SLA, otherwise Breached. |
| 6 | Session_Reminders | F | Reminder Message | `="Reminder: your session for "&C2&" starts at "&TEXT(D2,"hh:mm")&". Please join 10 minutes early."` | Builds the reminder text from the group and the session start time. |
| 7 | Team_Dashboard | B | Total Tickets | `=COUNTIF(Tickets!E:E,A2)` | Counts the team's tickets. |
| 8 | Team_Dashboard | C | Still Open | `=COUNTIFS(Tickets!E:E,A2,Tickets!H:H,"<>Closed")` | Counts the team's tickets that are not Closed. |
| 9 | Team_Dashboard | D | SLA Met | `=COUNTIFS(Tickets!E:E,A2,Tickets!K:K,"Met")` | Counts the team's tickets solved within the SLA. |
| 10 | Team_Dashboard | E | SLA Breached | `=COUNTIFS(Tickets!E:E,A2,Tickets!K:K,"Breached")` | Counts the team's tickets that missed the SLA. |
| 11 | Team_Dashboard | F | SLA Met % | `=IF(D2+E2=0,0,D2/(D2+E2))` | Met / (met + breached). |
| 12 | Team_Dashboard | G | Avg Resolution (hours) | `=IFERROR(AVERAGEIF(Tickets!E:E,A2,Tickets!J:J),0)` | Average resolution hours of the team's closed tickets. |
| 13 | Team_Dashboard | Totals row | Totals | `=SUM(B2:B4)` | All-teams total for each column. |

## Tools used

`Google Sheets` · `VLOOKUP` · `COUNTIFS / AVERAGEIF` · `Data validation dropdowns` · `Conditional formatting` · `Slack` · `WhatsApp`

## Try it yourself

| | Link |
|---|---|
| Sample dashboard, with filters | [Open](https://elhousainsalah.github.io/p/ticketing/) |
| Try it yourself: change the rules or edit the data and everything recalculates | [Open](https://elhousainsalah.github.io/p/ticketing/try.html) |
| The Google Sheet, view only | [Open](https://docs.google.com/spreadsheets/d/1XKs-9JHJ9GdTDKCGoAJkdEBPuYZKzsDWjCwyupn3vEM/edit?usp=sharing) |
| Your own editable copy of the sheet | [Make a copy](https://docs.google.com/spreadsheets/d/1XKs-9JHJ9GdTDKCGoAJkdEBPuYZKzsDWjCwyupn3vEM/copy) |
| The sample as an Excel file | [Download](https://github.com/elhousainsalah/ticketing-workflow/raw/main/sample/ticketing_workflow_sample.xlsx) |

## Data

All data in this project is **made up for the demo**. No client or employer data is included.

| Tab | What it holds |
|---|---|
| `Tickets` | 100 tickets, January 2026 |
| `Routing_Rules` | 10 issue types, each with its team, priority and target hours |
| `Session_Reminders` | 50 session reminders |
| `Team_Dashboard` | 3 teams with open tickets, SLA met and average hours |

## Limits

- Routing looks up the issue type. A new kind of issue needs its own row in Routing_Rules.
- SLA hours are counted on the clock, not in working hours.
- The demo covers one month of tickets. A longer period would need a month filter on the dashboard.

## Keywords

`ticketing system` · `help desk workflow` · `issue tracking` · `SLA tracking` · `incident routing` · `customer support operations` · `EdTech operations` · `Slack` · `workflow automation` · `Google Sheets`

## What I learned

Designing a process, not only a sheet: categories, routing rules, SLAs and clear team ownership.

---

<p align="center"><b>Elhousain Salah Moustafa</b> · Operations &amp; Data Analytics · <a href="https://www.linkedin.com/in/elhousain-salah-moustafa">LinkedIn</a> · <a href="https://github.com/elhousainsalah">All projects</a></p>
