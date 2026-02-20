_Owner: Team | Last updated: 2026-02-20 | Status: Draft_

# System Design (with diagrams)

> The big picture: main parts, how they talk, data flow, key assumptions, and links to important resources (Design Doc). Builds a shared mental model so teammates and reviewers can follow your design.

## Big picture
### Components
- **Client/UI**: The web app where users interact with the platform (built with React.js, Vue.js, or other technologies).
  - Handles login, registration, account recovery, and in-app navigation.
  - Displays chat lobbies and friends list once logged in.
  
- **API/service(s)**: RESTful APIs that handle communication between the frontend and backend.
  - Endpoints for user registration, account recovery (password reset, passcode), and modifying user info (email/password).
  - Endpoints for creating and managing chat lobbies.
  - Authentication services for login/logout and session management.

- **Data store(s)**:
  - **MySQL RDS**: Used for storing persistent data such as user account information, friendships, and chat lobby details.
  - **Redis**: Used for storing transient data like lobby connections, user presence information, and sub-room metadata, with a TTL (time-to-live) to remove expired entries.

- **External dependencies**: Any third-party services or libraries (e.g., authentication providers, email services for password recovery, etc.).

### Data flow
1. **User logs in**: The frontend sends credentials to the API via a login request, and the API validates against MySQL. Redis is used for session management.
2. **Account recovery**: The user requests a password reset, and the API interacts with an email service (like SendGrid) to send recovery instructions. The updated password is then stored in MySQL.
3. **Lobby creation**: After login, the user can create new chat lobbies. The API handles the creation and persists the lobby data in MySQL.
4. **Connecting to lobby**: Users join chat lobbies, and their presence info is stored in Redis (e.g., in real-time for active lobbies).
5. **Presence tracking**: As users enter or leave lobbies or sub-rooms, presence info is updated in Redis.
6. **Friends list management**: The user can add/remove friends. This data is stored and updated in MySQL.

## Diagram
Use a simple diagram that communicates the main parts and how they talk.

```mermaid
flowchart LR
  User --> UI
  UI --> API
  API -->|User Info| MySQL
  API -->|Presence Info| Redis
  UI -->|Session| Redis
  API -->|Create Lobby| MySQL
  API -->|Lobby Info| Redis
```