_Owner: TBD | Last updated: 2026-01-09 | Status: Draft_

# Developer Setup & Project Conventions

> Step-by-step: how to get the code, set it up, run it, and where things live in the repo. Reduces setup time for new contributors and TAs and avoids “works on my machine.”

## Quick start (step-by-step)
1. Clone the repo
2. Install prerequisites
3. Configure environment
4. Run locally
5. Run tests

## Prerequisites
- Runtime(s): .NET 8.0 SDK, Node 20+
- Package manager(s): Nuget and NPM
- Database(s): MySQL
- Tooling (Docker/Make/etc.): Docker, Visual Studio, VSCode

## Clone and setup backend
```bash
git clone https://github.com/CS46x/cs46x-realtime-service.git
cd cs46x-realtime-service
```

## Environment variables
- `TBD` = TBD
- `TBD` = TBD

## Run locally
```bash
# start deps
TBD

# run app
TBD
```

## Repo layout (conventions)
- `/cs46x.realtime.api`: Contains source code for .NET backend application.
- `/infrastructure`: Contains AWS CDK (TypeScript) stacks for deploying infrastructure.
