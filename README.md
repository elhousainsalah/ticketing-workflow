<p align="center"><img src="assets/banner.svg" alt="Issue Ticketing Workflow: Team Routing, SLA Tracking & Session Reminders" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets"> <img src="https://img.shields.io/badge/Slack-4A154B?style=for-the-badge" alt="Slack"> <img src="https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"> <img src="https://img.shields.io/badge/2025-13807A?style=for-the-badge" alt="2025"> <img src="https://img.shields.io/badge/Demo%20data-6E7781?style=for-the-badge" alt="Demo data"></p>

# Issue Ticketing Workflow: Team Routing, SLA Tracking & Session Reminders

**Workflow design | Google Sheets | 2025 | Co-designed at iSchool (EdTech)**

A ticketing workflow that gives every session issue a category, sends it to the right team with a priority and a deadline, and measures how fast each team resolves it.

> [!NOTE]
> This is a demo rebuilt with **made-up data**. It shows how the real system was designed and built; no client or employer data is included.

### Real project vs this demo

- **Real project (iSchool):** the ticket section was built into the company's in-house platform (instructor, learner and admin accounts) and routed issues for 500+ instructors and 500K+ learners across 3K+ daily sessions. Slack went from about 1,500 channels, roughly one per instructor, to 6 team channels, one of them shared with Customer Support to follow every ticket until it was solved. Response time became 80% faster (from 5 minutes to 1) with 100% uptime.
- **This demo:** 60 made-up tickets, 7 issue categories, 3 teams and 20 sessions.


### Project details

| | |
|---|---|
| **Role** | Proposed the centralized workflow as an Operations Specialist, presented it to the technical team, and worked with them through implementation and adoption |
| **Company** | iSchool, an EdTech company teaching coding to children: 500+ instructors, 500K+ learners and 3K+ daily sessions |
| **Timeline** | About a month from the first design to the workflow running with the teams, closed in October 2025 (the date is when the last task was done) |
| **What it covers** | Issues routed to Moderation, Operations and Customer Support, with priority and SLA, plus a dashboard where each instructor sees all their sessions and gets a WhatsApp reminder for every session added |
| **Results** | Slack cut from about 1,500 channels to 6, and 80% faster response (from 5 minutes to 1) with 100% uptime |

## Contents

[Problem](#the-problem-it-solved) · [Before and after](#before-and-after) · [How it works](#how-it-works) · [Preview](#preview) · [Walkthrough](#walkthrough-every-tab-in-order) · [How I built it](#how-i-built-it) · [Key formulas](#key-formulas) · [Try it](#try-the-sample)

## The problem it solved

- Session issues came in through many Slack channels with no clear owner.
- The same issue could be handled twice or not at all.
- There was no way to measure response and resolution times.

## Before and after

| Before | After |
|---|---|
| Issues arrived in many Slack channels with no owner. | Every issue has one owner, a priority and an SLA. |
| The same issue handled twice or not at all. | Breached tickets are visible at once. |
| No measure of response time. | Team performance measured week by week. |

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

## Outcome

- Every issue has one owner and a deadline.
- Breached tickets show in red, so late work is visible at once.
- Each team's performance can be measured week by week.

## Key formulas

```
Assigned team       =VLOOKUP(D2,Routing_Rules!$A:$D,2,FALSE)
Resolution (hours)  =IF(I2="","",ROUND((I2-B2)*24,2))
SLA result          =IF(J2="","Pending",IF(J2<=G2,"Met","Breached"))
```

## Tools used

`Google Sheets` · `VLOOKUP` · `COUNTIFS / AVERAGEIF` · `Data validation dropdowns` · `Conditional formatting` · `Slack` · `WhatsApp`

## Try the sample

Download [`sample/ticketing_workflow_sample.xlsx`](sample/ticketing_workflow_sample.xlsx): 60 tickets, 7 categories, 3 teams, 20 sessions.

## Skill this project added

Designing a process, not only a sheet: categories, routing rules, SLAs and clear team ownership.

---

<p align="center"><b>Elhousain Salah Moustafa</b> · Operations &amp; Data Analytics · <a href="https://www.linkedin.com/in/elhousain-salah-moustafa">LinkedIn</a> · <a href="https://github.com/elhousainsalah">All projects</a></p>
