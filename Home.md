_Owner: Talat Ali, Adam Boudraa, Scott Ladd | Last updated: 2026-03-25 | Status: Active_

# Arena Raid - Start Here

**Arena Raid** is a platform that brings players of classic PC games together with game lobbies, text and voice chat, sub-rooms for match organization, friends lists, and direct messaging, all hosted on AWS.

- **Live site:** https://client.arenaraid.com

---

## Quick Links

| | |
|---|---|
| **Get running** | [Developer Setup & Project Conventions](<Developer Setup & Project Conventions>) |
| **How to use the app** | [User Guide](<User Guide>) |
| **Understand the system** | [System Design (with diagrams)](<System Design (with diagrams)>) |
| **See the API** | [API Spec](<API Spec>) |
| **Data model** | [Data Model & Schemas](<Data Model & Schemas>) |

---

## Wiki Pages

- [Project Overview & Goals](<Project Overview & Goals>) - Problem statement, who benefits, and success criteria.
- [Team Standards for Development](<Team Standards for Development>) - Agile process, coding standards, branching, CI/CD, and code review.
- [Requirements & Scope](<Requirements & Scope>) - Functional and non-functional requirements, user stories, risks, and scope boundaries.
- [System Design (with diagrams)](<System Design (with diagrams)>) - Architecture, components, data flow, and storage strategy.
- [Developer Setup & Project Conventions](<Developer Setup & Project Conventions>) - Clone, configure, and run the project locally.
- [Decision Log (short design notes)](<Decision Log (short design notes)>) - Dated design decisions with context and rationale.
- [Release Plan & Notes (milestones/demos)](<Release Plan & Notes (milestones - demos)>) - Per-milestone: what's new, how to try it, known issues.
- [Handoff, Reflection, and Future Work](<Handoff, Reflection, and Future Work>) - Current limits and future work
- [API Spec](<API Spec>) - Authentication, account, and arena endpoints.
- [Data Model & Schemas](<Data Model & Schemas>) - MySQL and Redis entities, relationships, and storage strategy.
- [Licenses & Credits](<Licenses & Credits>) - Third-party dependencies, licenses, and attributions.
- [GenAI Usage Log & Citations](<GenAI Usage Log & Citations>) - How AI was used, prompts, outputs, and verification steps.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Angular 21, TypeScript, Bootstrap 5, SignalR client |
| Backend | .NET 8 / ASP.NET Core, C#, SignalR |
| Database | MySQL (EF Core + ASP.NET Identity) |
| Cache / Real-time state | Redis (StackExchange.Redis) |
| Voice | mediasoup (WebRTC SFU) |
| Infrastructure | AWS (CDK, ECS, RDS, ElastiCache, SES) |
| CI/CD | GitHub Actions |

---

## Demo Checklist

- [X] Account registration
- [X] Account login
- [X] Join a game lobby
- [X] Create a room within a lobby
- [X] Text chat in lobbies and rooms
- [X] Voice chat in a room
- [X] Manage friends list (add / remove)
- [X] Send and receive direct messages

---

## Repositories

- **Frontend:** `cs46x-frontend-app`
- **Backend / Realtime Service:** `cs46x-realtime-service`
- **Wiki:** `cs46x-wiki` (this repo)
