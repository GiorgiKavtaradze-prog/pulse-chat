# Whop Messenger Backend — Product Requirements Document (PRD)

---

## 🧭 Product Overview

A backend service supporting the **Whop Real-Time Messenger Platform**. It implements a dual-protocol architecture: REST APIs for static data operations (authentication, user directory queries, message insertions) and WebSockets (via Socket.io) for real-time client state synchronization (presence tracking, room events, typing/message delivery indicators).

---

## 🎯 Core Product Goals

1. **Secure Session Auth** — Authenticate clients using standard JWT tokens, which are stored in httpOnly, secure cookies called `accessToken` rather than client-accessible localStorage/Authorization headers.
2. **Instant Message Streaming** — Enable sub-second message delivery within active rooms with minimal overhead.
3. **Room Isolation** — Ensure that socket events and payload emissions are strictly scoped to the participants of specific chat rooms.
4. **Rich Attachments** — Support media attachments by integrating Cloudinary for image hosting and optimization.

---

## 🛠️ Technology Stack

- **Runtime:** Node.js (TypeScript)
- **Web Server Framework:** Express 5 (using `asyncHandler` wrappers for all routes)
- **Database ORM:** Mongoose (MongoDB)
- **Auth Guard Strategy:** Passport.js (`passport-jwt` extraction from request cookies)
- **Payload Validation:** Zod schemas
- **Real-Time Layer:** Socket.io
- **Media Host:** Cloudinary CDN

---

## 🗄️ Database Schemas (Mongoose)

### 👤 User Model (`models/user.model.ts`)
Stores user profiles and passwords securely. Passwords are automatically hashed via `bcrypt` pre-save middleware.

| Field | Type | Options | Description |
| :--- | :--- | :--- | :--- |
| `name` | `String` | `required: true` | User's display name |
| `email` | `String` | `required: true`, `unique: true`, `trim: true`, `lowercase: true` | Login email identifier |
| `password` | `String` | `required: true` | Hashed password |
| `avatar` | `String` | `default: null` | Cloudinary asset URL |

### 💬 Chat Model (`models/chat.model.ts`)
Defines chat spaces (both direct 1-on-1 chats and group channels).

| Field | Type | Options | Description |
| :--- | :--- | :--- | :--- |
| `participants` | `[ObjectId]` | `ref: "User"`, `required: true` | Array of User IDs belonging to the room |
| `lastMessage` | `ObjectId` | `ref: "Message"`, `default: null` | ID of the most recent message sent |
| `isGroup` | `Boolean` | `default: false` | Indicator if the room is a Group Chat |
| `groupName` | `String` | `optional` | Text name for group channels |
| `createdBy` | `ObjectId` | `ref: "User"`, `required: true` | Creator of the chat channel |

### ✉️ Message Model (`models/message.model.ts`)
Stores message historical logs.

| Field | Type | Options | Description |
| :--- | :--- | :--- | :--- |
| `chatId` | `ObjectId` | `ref: "Chat"`, `required: true` | Target Chat ID |
| `sender` | `ObjectId` | `ref: "User"`, `required: true` | ID of the sender |
| `content` | `String` | `optional` | Text string content |
| `image` | `String` | `optional` | Uploaded image URL |
| `replyTo` | `ObjectId` | `ref: "Message"`, `default: null` | Message ID this entry is replying to |

### 🗄️ Database Relationships Diagram (ERD)

The following entity relationship diagram shows how the core MongoDB database schemas relate to each other:

```mermaid
erDiagram
    USER {
        ObjectId id PK
        String name
        String email
        String password
        String avatar
    }
    CHAT {
        ObjectId id PK
        ObjectIdArray participants FK
        ObjectId lastMessage FK
        Boolean isGroup
        String groupName
        ObjectId createdBy FK
    }
    MESSAGE {
        ObjectId id PK
        ObjectId chatId FK
        ObjectId sender FK
        String content
        String image
        ObjectId replyTo FK
    }
    USER ||--o{ CHAT : participates
    USER ||--o{ MESSAGE : sends
    CHAT ||--o{ MESSAGE : contains
    MESSAGE ||--o| MESSAGE : replies_to
```

---

## 🔒 API Endpoints & Validation Rules

All data payloads must match their respective Zod validation schemas prior to running service layers.

### Authentication Endpoint Group (`/api/auth`)
- **POST `/register`**
  - Schema: `registerSchema` (requires `name`, `email`, `password`)
  - Response: Created User profile JSON, sets `accessToken` cookie.
- **POST `/login`**
  - Schema: `loginSchema` (requires `email`, `password`)
  - Response: Authenticated User profile JSON, sets `accessToken` cookie.
- **POST `/logout`**
  - Response: Clears the `accessToken` cookie.
- **GET `/status`**
  - Auth required.
  - Response: Refreshed profile JSON.

### User Group (`/api/user`)
- **GET `/all`**
  - Auth required.
  - Response: List of all users in the system (for starting new conversations).

### Chat/Message Group (`/api/chat`)
- **POST `/create`**
  - Schema: `createChatSchema` (requires `participantId` for 1-on-1 or `participants` array and `groupName` for groups)
  - Response: The matching Chat document. Emits a `chat:new` event to all participant user rooms via WebSockets.
- **GET `/all`**
  - Response: List of all chats containing the active user.
- **GET `/:id`**
  - Schema: `chatIdSchema` (extracts chat `id`)
  - Response: Chat details and message array history.
- **POST `/message/send`**
  - Schema: `sendMessageSchema` (requires `chatId`, optional `content`, optional base64/url `image`, and optional `replyToId`)
  - Process: Uploads image to Cloudinary if supplied, builds the Message, updates `chat.lastMessage`, and broadcasts.
  - Response: Sends back the message payload.

---

## 🔌 Socket.io Handlers & Events

### Connection Lifecycle
On client connection:
1. Extract cookie from the request handshake headers (`socket.handshake.headers.cookie`).
2. Verify token against the JWT secret. Connect if valid; disconnect if invalid.
3. Store user ID as `socket.userId`.
4. Register connection mapping into the server's `onlineUsers` map.
5. Create a personal room: `socket.join("user:${userId}")` to send targeted socket alerts.
6. Broadcast updated online users to all connections: `io.emit("online:users", Array.from(onlineUsers.keys()))`.

### Room Joining
- **Event:** `chat:join`
  - Handler checks if `socket.userId` is a participant in the requested `chatId`.
  - Joins room: `socket.join("chat:${chatId}")`.
- **Event:** `chat:leave`
  - Leaves room: `socket.leave("chat:${chatId}")`.

### Disconnection
On socket close:
1. Delete mapping from `onlineUsers` map.
2. Broadcast updated list to all active users on `online:users` event.

*Last updated: July 2026*