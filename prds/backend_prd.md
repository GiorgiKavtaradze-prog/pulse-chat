# Whop Messenger Backend — Product Requirements Document

## 1. Product Overview
This backend service powers the Whop real-time messenger experience. It combines a REST API layer for durable operations such as authentication, user lookup, and message persistence with a Socket.io layer for low-latency collaboration features including presence, room updates, and instant message delivery.

> [!TIP]
> The system is designed around a clear separation of concerns: routes validate input, services handle business logic, and socket events broadcast state changes in real time.

---

## 2. Product Goals
1. Deliver secure, cookie-based authentication for trusted sessions.
2. Enable sub-second message propagation across chat rooms.
3. Ensure socket events remain scoped to the correct participants.
4. Support rich media attachments through Cloudinary.
5. Maintain a clean and reliable data model for users, chats, and messages.

---

## 3. Technology Stack
- Runtime: Node.js with TypeScript
- Framework: Express 5
- Database: MongoDB with Mongoose
- Auth: Passport.js with JWT via cookies
- Validation: Zod
- Realtime: Socket.io
- Media: Cloudinary CDN

---

## 4. Core Data Models

### User
| Field | Type | Notes |
| :--- | :--- | :--- |
| name | String | Required display name |
| email | String | Unique, normalized login identifier |
| password | String | Hashed password storage |
| avatar | String | Optional Cloudinary URL |

### Chat
| Field | Type | Notes |
| :--- | :--- | :--- |
| participants | ObjectId[] | Members of the room |
| lastMessage | ObjectId | Most recent message reference |
| isGroup | Boolean | Indicates whether the room is a group |
| groupName | String | Optional group display name |
| createdBy | ObjectId | Chat creator |

### Message
| Field | Type | Notes |
| :--- | :--- | :--- |
| chatId | ObjectId | Parent chat |
| sender | ObjectId | Message author |
| content | String | Optional text content |
| image | String | Optional image URL |
| replyTo | ObjectId | Optional reply reference |

```mermaid
erDiagram
    USER ||--o{ CHAT : participates
    USER ||--o{ MESSAGE : sends
    CHAT ||--o{ MESSAGE : contains
    MESSAGE ||--o| MESSAGE : replies_to
```

---

## 5. API Requirements
All incoming payloads must pass through the appropriate Zod schema before the service layer is invoked.

### Authentication
- POST /api/auth/register
- POST /api/auth/login
- POST /api/auth/logout
- GET /api/auth/status

### Users
- GET /api/user/all

### Chats and Messages
- POST /api/chat/create
- GET /api/chat/all
- GET /api/chat/:id
- POST /api/chat/message/send

---

## 6. Socket.io Expectations
### Connection lifecycle
1. Read the JWT from the handshake cookies.
2. Validate the token and attach the user ID to the socket.
3. Register the socket in the online users map.
4. Join the private user room for targeted events.
5. Broadcast updated online user IDs to all connected clients.

### Room behavior
- chat:join joins a room for the selected chat.
- chat:leave removes the client from that room.

### Outbound events
- online:users
- chat:new
- chat:update
- message:new

---

## 7. Quality Expectations
- Keep controllers thin and consistent.
- Use asyncHandler for every controller function.
- Use HTTPSTATUS constants instead of raw status codes.
- Keep WebSocket logic centralized and reusable.

*Last updated: July 2026*