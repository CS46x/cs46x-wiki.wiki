_Owner: Team | Last updated: 2026-02-20 | Status: Draft_

# Requirements & Scope

> Your key project requirements in condensed form. Include any important user stories, features or detailed specifications, metrics (e.g., responsiveness, reliability, projected number of users), project risks, plus links to important resources (Requirements Doc). Keeps the project feasible and ties testing back to intent.

## Condensed requirements

### Functional requirements
1. Users can register, authenticate, and maintain a session securely.
2. Users can join game-specific lobbies and communicate via real-time text chat.
3. Users can create and join sub-rooms within lobbies.
4. Users can indicate readiness and moderators can launch matches.
5. Users can manage a friends list (add/remove).
6. Users can send direct messages to friends.
7. Users can communicate via voice within sub-rooms.
8. System stores persistent data (accounts, friendships, lobby metadata) in MySQL RDS and transient real-time state (presence, sub-room membership, readiness) in Redis.

### Non-functional requirements (metrics)
- **Responsiveness**  
  - UI interactions ≤ 200ms for typical API requests.  
  - Real-time chat message delivery ≤ 300ms under normal load.  
  - Voice latency acceptable for small-group coordination (< 250ms target).

- **Reliability**  
  - Target 99% uptime during Alpha phase.  
  - Graceful handling of Redis cache expiration (no system crash if transient state expires).  
  - No data loss for persistent data stored in MySQL RDS.

- **Scale / projected users**  
  - Initial Alpha target: 50–100 concurrent users.  
  - Designed to scale horizontally at API layer.  
  - Redis used to support real-time presence at moderate concurrency.

- **Security baseline**  
  - Secure password hashing (e.g., bcrypt or Argon2).  
  - HTTPS enforced for all client-server communication.  
  - JWT-based authentication with expiration.  
  - Basic input validation and protection against common vulnerabilities (SQL injection, XSS).  
  - Role-based checks for moderator-only actions.

## Key user stories
- As a **new user**, I want **to create an account and log in**, so that **I can access the platform**.
- As a **player**, I want **to join a game-specific lobby**, so that **I can find others playing the same game**.
- As a **player**, I want **to chat in a lobby**, so that **I can coordinate before a match**.
- As a **player**, I want **to create or join a sub-room**, so that **I can organize a specific match**.
- As a **moderator**, I want **to launch a match when all players are ready**, so that **matches start in a controlled way**.
- As a **user**, I want **to add friends and send them messages**, so that **I can stay connected outside of lobbies**.
- As a **player in a sub-room**, I want **voice chat**, so that **I can coordinate in real time**.

## Scope

### In-scope (this term / Alpha MVP)
- Account registration and login
- Basic session management
- Game-specific lobbies (e.g., classic titles like Quake)
- Real-time text chat within lobbies
- Sub-rooms within lobbies
- Readiness indicators
- Moderator-controlled match launch
- Friends list management
- Direct messaging (session-based)
- Voice chat within sub-rooms
- Cloud-hosted deployment (AWS-based infrastructure)

### Out-of-scope
- Automated matchmaking
- Skill-based player ranking
- Persistent chat history
- Persistent match history
- Multi-factor authentication
- Account recovery (for Alpha, if previously excluded)
- Moderation tools (reporting/blocking)
- Advanced voice processing (noise suppression, recording)
- Large-scale production hardening (enterprise-level monitoring and observability)

## Project risks (high-level)
- **Risk:** Real-time performance degradation under higher concurrency  
  → Mitigation: Load testing at 2× expected Alpha traffic; Redis-based presence design; horizontal scaling of API.

- **Risk:** Voice integration complexity and latency issues  
  → Mitigation: Limit group size in Alpha; test in controlled environments before demo.

- **Risk:** Session/authentication bugs leading to unauthorized access  
  → Mitigation: Unit + integration tests around auth flows; token expiration validation.

- **Risk:** Scope creep before Alpha  
  → Mitigation: Strict adherence to MVP feature list; defer enhancements to post-Alpha roadmap.

- **Risk:** Redis data loss affecting active rooms  
  → Mitigation: Clear separation between transient and persistent data; rebuild transient state safely on reconnect.
