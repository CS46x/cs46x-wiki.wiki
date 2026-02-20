_Owner: Team | Last updated: 2026-02-20 | Status: Draft_

# Release Plan & Notes (milestones/demos)

> For each milestone: what’s new, how to try it, and known issues. Helps you plan demos, communicate change, and track progress over the term.

## Milestones

### Milestone 1 — Core Platform Infrastructure & Authentication (Target: 2026-02-08)
**Overall Goal**  
Establish a functional cloud-hosted foundation that supports user accounts and secure access to the platform.

**What’s new**
- AWS-hosted backend services deployed (compute, storage, and networking).
- User account creation and login implemented.
- Basic session management and secure user authentication.

**How to try it**
1. Sign up for a new account through the web interface.
2. Log in with the created credentials.
3. Check session persistence across multiple actions (e.g., logging in and logging out).

**Known issues**
- No advanced security hardening in place.
- Account recovery and multi-factor authentication not yet implemented.
- No production-level monitoring or logging.

**Requirements and Use-Cases Satisfied**
- User can create an account and log in securely.
- The system supports multiple concurrent users.

---

### Milestone 2 — Game Lobby System (Target: 2026-02-12)
**Overall Goal**  
Provide users with organized game-specific lobbies to communicate and prepare for matches.

**What’s new**
- Creation of game-specific chat lobbies (e.g., Quake 1, 2, 3).
- Real-time text chat within each lobby.
- User presence indicators (joined/left).

**How to try it**
1. Select and join a game-specific lobby (e.g., Quake).
2. Test sending and receiving messages in the lobby chat.
3. Monitor user presence in the lobby (joined/left status).

**Known issues**
- No moderation tools for chat.
- Chat history not persistent.
- Lobbies only for selected games; no cross-game lobbies.

**Requirements and Use-Cases Satisfied**
- Players can join a game-specific lobby.
- Players can communicate via text chat.
- Players can see other players in the lobby.

---

### Milestone 3 — Sub Rooms & Match Organization (Target: 2026-02-19)
**Overall Goal**  
Enable creation of rooms and match organization within game lobbies.

**What’s new**
- Ability to create and join sub-rooms within each game lobby.
- Introduced player "ready" status indicators.
- Moderator-controlled match launch functionality.

**How to try it**
1. Create a sub-room within a game lobby.
2. Set player readiness status and launch the match as a moderator.
3. Test the “ready” indicators and the match launch flow.

**Known issues**
- No automated matchmaking system in place.
- No persistence for match history or results.

**Requirements and Use-Cases Satisfied**
- Players can organize matches in sub-rooms.
- Players can indicate readiness.
- Moderator can launch a match for ready players.

---

### Milestone 4 — Social Features (Friends & Direct Messaging) (Target: YYYY-MM-DD)
**Overall Goal**  
Support social interactions among players through direct messaging and friends list.

**What’s new**
- Friends list management (add/remove friends).
- Direct text messaging between friends.
- Online/offline status indicators.

**How to try it**
1. Add a friend and send a direct message.
2. View the online/offline status of a friend.
3. Remove a friend from the list and check if updates are reflected.

**Known issues**
- No friend recommendations.
- No user blocking or reporting features.
- Messaging history is lost after the session ends.

**Requirements and Use-Cases Satisfied**
- Players can maintain a friends list and send messages.
- Players can see when friends are online.

---

### Milestone 5 — Voice Chat Integration (Target: YYYY-MM-DD)
**Overall Goal**  
Enable real-time voice chat within sub-rooms to support in-game coordination and general communication.

**What’s new**
- Voice chat within sub-rooms.
- Ability to join and leave voice sessions.
- Basic audio controls for small groups.

**How to try it**
1. Join a sub-room and initiate a voice chat.
2. Test the join/leave functionality for voice sessions.
3. Ensure basic audio quality for small group discussions.

**Known issues**
- No noise suppression or audio enhancement features.
- Cannot cross voice chat between multiple rooms.
- No moderation or voice recording features.

**Requirements and Use-Cases Satisfied**
- Players can communicate via voice in sub-rooms.
- Voice chat is available in active match rooms.

---

### Milestone 6 — Final Alpha (MVP) (Target: YYYY-MM-DD)
**Overall Goal**  
Deliver a functional cloud-based Alpha version of the platform that enables players to organize and launch classic games using integrated social and communication features.

**What’s new**
- Complete feature set from Milestones 1–5.
- Fully integrated platform with user authentication, game-specific lobbies, match organization, social features, and voice chat.

**How to try it**
1. Complete all core features (account creation, login, game lobbies, sub-rooms, social features, and voice chat).
2. Organize a match in a game lobby and use all communication features.
3. Test voice chat, messaging, and friends list.

**Known issues**
- No automated matchmaking.
- No persistence for conversation history or match results.
- No account recovery or multi-factor authentication.

**Major Requirements & Use-Cases Satisfied**
- User authentication and access to the platform.
- Players can organize matches and communicate in real time (text and voice).
- Social interaction through friends and messaging features.

---

## Demo readiness checklist (per milestone)
- [X] **Tests passing**: Ensure all unit and integration tests are successful.
- [ ] **Demo script updated**: [Demo Scripts](<Demo Scripts>) — Ensure the script reflects the features demonstrated in the milestone.
- [ ] **Release notes updated**: [Release Notes / Changelog](<Release Notes - Changelog>) — Include a summary of what’s new, any known issues, and any updates made to the app.
- [X] **Deployment pipeline checks**: Ensure the deployment pipeline passes all checks before demoing.
- [X] **Version tagging**: Confirm that the release is tagged in the version control system (e.g., `v1.0.0`).
- [ ] **Feedback collection**: Set up channels for collecting feedback from demo participants.

---