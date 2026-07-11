# 💬 Whop — Real-Time Messenger Platform

[![React v19](https://img.shields.io/badge/React-v19.x-61DAFB?logo=react&logoColor=black&style=flat-square)](https://react.dev)
[![Node v22](https://img.shields.io/badge/Node-v22.x-339933?logo=node.js&logoColor=white&style=flat-square)](https://nodejs.org)
[![Socket.io](https://img.shields.io/badge/Socket.io-v4.8.x-010101?logo=socket.io&logoColor=white&style=flat-square)](https://socket.io)
[![Tailwind CSS v4](https://img.shields.io/badge/Tailwind--CSS-v4.1.x-38B2AC?logo=tailwind-css&logoColor=white&style=flat-square)](https://tailwindcss.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-v5.9.x-3178C6?logo=typescript&logoColor=white&style=flat-square)](https://www.typescriptlang.org)
[![MongoDB](https://img.shields.io/badge/MongoDB-v8.19.x-47A248?logo=mongodb&logoColor=white&style=flat-square)](https://www.mongodb.com)

A high-performance, real-time chat application built using the modern MERN stack. Designed with a sleek aesthetic, fast cookie-based authentication, interactive rooms, image uploading, and instant message streaming.

---

## ⚡ Core Features

- 🔐 **Secure Session Auth** — Cookie-based JWT authentication (`accessToken` stored in httpOnly cookie).
- 🔌 **Instant Messaging** — Bi-directional real-time message streaming with low-latency via Socket.io.
- 💬 **Flexible Rooms** — Support for both direct one-on-one chats and custom multi-user Group Chats.
- 🟢 **Presence Tracking** — Dynamic online and offline indicators for users.
- 🔁 **Message Replies** — Threaded message structure allowing users to reply directly to specific messages.
- 📁 **Cloudinary Media Storage** — Upload images seamlessly from the client.
- 🌗 **Light & Dark Mode** — Premium custom theme selector.
- 📱 **Fully Responsive UI** — Built for mobile, tablet, and desktop viewports using Tailwind CSS v4 and shadcn/ui.

---

## 🛠️ Architecture & Tech Stack

### Backend
- **Node.js** & **Express 5** — For the REST server.
- **Socket.io** — Real-time event communication.
- **MongoDB** & **Mongoose** — Schemas and database models.
- **Passport.js (passport-jwt)** — Handles authentication guards via secure cookies.
- **Zod** — Strict payload validation at the route boundary.
- **Cloudinary** — For CDN-optimized image attachments.

### Client
- **React 19** — Frontend component framework.
- **Vite** — High-speed build tool and hot module replacement.
- **Zustand** — Ultra-lightweight global state management (persisted theme and auth state).
- **Axios** — HTTP requests client.
- **Tailwind CSS v4** & **shadcn/ui** — Beautiful visual layout.

---

## 🏗️ Architecture & Data Flow

Whop utilizes a fully responsive, event-driven reactive architecture. The diagram below illustrates how client interactions, REST APIs, real-time Socket.io streams, and third-party media storage coordinate:

```mermaid
graph TD
    classDef client fill:#0f172a,stroke:#38bdf8,stroke-width:2px,color:#fff;
    classDef backend fill:#1e1b4b,stroke:#818cf8,stroke-width:2px,color:#fff;
    classDef external fill:#1c1917,stroke:#a855f7,stroke-width:2px,color:#fff;
    classDef database fill:#020617,stroke:#22c55e,stroke-width:2px,color:#fff;

    subgraph ClientSpace ["Client Space (React SPA)"]
        R[React 19 Frontend]:::client
        Z[Zustand Client State]:::client
        SI[Socket.io-client]:::client
    end

    subgraph BackendRest ["REST API Layer"]
        G[Passport JWT Guard]:::backend
        C[Controllers & Services]:::backend
        V[Zod Validator]:::backend
    end

    subgraph BackendWS ["Socket.io Server"]
        SE[Socket Connection / Rooms]:::backend
        OM[onlineUsers Map]:::backend
    end

    subgraph Storage ["Storage Layer"]
        DB[(MongoDB Database)]:::database
        CL[Cloudinary CDN]:::external
    end

    %% Flow lines
    R -->|1. REST Request| G
    G -->|2. Validate JWT Cookie| V
    V -->|3. Business Logic| C
    C -->|4. Read/Write| DB
    R -->|Upload Media| CL
    CL -->|Secure Image URL| R
    R <-->|Bi-directional Sync| SI
    SI <-->|Socket Events| SE
    SE -->|Sync Active IDs| OM
    SE -->|Update lastMessage| DB
    R -->|Local Sync| Z
```

---

## 📂 Project Directory Structure

```
MERN-RealTime-Messagers-Platform/
├── backend/                  # REST API & Socket.io server
│   ├── src/
│   │   ├── config/          # Configurations (database, env, passport)
│   │   ├── controllers/     # API request handlers
│   │   ├── lib/             # Utilities (Socket emitter functions, Cloudinary)
│   │   ├── middlewares/     # Error handlers & Auth guards
│   │   ├── models/          # Mongoose Schemas (User, Chat, Message)
│   │   ├── routes/          # API route definitions
│   │   ├── services/        # Business logic & Database queries
│   │   └── validators/      # Zod validation schemas
│   └── tsconfig.json
├── client/                   # Vite React SPA client
│   ├── src/
│   │   ├── components/      # Reusable UI controls & Chat panel layout
│   │   ├── hooks/           # Custom React hooks (socket management)
│   │   ├── layouts/         # App view grids
│   │   ├── pages/           # Page routes (auth, chat rooms)
│   │   ├── routes/          # Navigation guards
│   │   └── types/           # Type declarations
│   └── vite.config.ts
└── prds/                     # Product Requirements Documents
```

---

## ⚙️ Quickstart & Local Setup

### Prerequisite Environment Variables

Create `.env` files in both directories according to the following guidelines.

#### Backend Env Configuration
Create file [backend/.env](file:///d:/add-project/MERN-RealTime-Messagers-Platform/backend/.env):
```env
PORT=8000
NODE_ENV=development
MONGO_URI=mongodb://localhost:27017/messenger
JWT_SECRET=your_jwt_signing_secret
JWT_EXPIRES_IN=15m
FRONTEND_ORIGIN=http://localhost:5173

# Cloudinary credentials for image uploads
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

#### Client Env Configuration
Create file [client/.env](file:///d:/add-project/MERN-RealTime-Messagers-Platform/client/.env):
```env
VITE_API_URL=http://localhost:8000
```

### Installation Steps

1. **Clone the repository**
2. **Install Backend Dependencies & Start Server**
   ```bash
   cd backend
   npm install
   npm run dev
   ```
3. **Install Client Dependencies & Start Web Server**
   ```bash
   cd ../client
   npm install
   npm run dev
   ```
4. Access the web app in your browser at `http://localhost:5173`.

---

## 🌐 API Reference

### Authentication (`/api/auth`)

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `POST` | `/register` | Create a new user account | No |
| `POST` | `/login` | Log in and set `accessToken` cookie | No |
| `POST` | `/logout` | Log out and clear authentication cookie | Yes |
| `GET` | `/status` | Verify session validity & get user profile | Yes |

### User Management (`/api/user`)

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `GET` | `/all` | Retrieve all users list | Yes |

### Chat Rooms & Messages (`/api/chat`)

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `POST` | `/create` | Start/retrieve a 1-on-1 or group chat | Yes |
| `GET` | `/all` | Retrieve all chat rooms for the active user | Yes |
| `GET` | `/:id` | Get details and message history of a room | Yes |
| `POST` | `/message/send` | Send a message (text/image/reply) | Yes |

---

## 🔌 Socket.io Event Definitions

### Client-to-Server Events
- `chat:join` — Join a room `chat:${chatId}`. Takes payload `(chatId, callback)`.
- `chat:leave` — Leave a room `chat:${chatId}`.

### Server-to-Client Events
- `online:users` — Broadcasts list of all currently connected User IDs.
- `chat:new` — Notifies participants of a newly created chat room.
- `chat:update` — Updates last message metadata for room previews (`{ chatId, lastMessage }`).
- `message:new` — Delivers a new message payload in real-time to members in a chat room.

---

## 📜 License

A valid commercial license is required for deployments making sales or generating revenue.

👉 Get a license here: [GiorgiKavtaradze Gumroad](https://giorgikavtaradze.gumroad.com/l/puvbkz)  
Read the full license agreement in [GIORGKAVTARADZE-LICENSE.md](file:///d:/add-project/MERN-RealTime-Messagers-Platform/GIORGKAVTARADZE-LICENSE.md).

*Last updated: July 2026*