# 💬 Whop — Real-Time Messenger Platform

[![React v19](https://img.shields.io/badge/React-v19.x-61DAFB?logo=react&logoColor=black&style=flat-square)](https://react.dev)
[![Node v22](https://img.shields.io/badge/Node-v22.x-339933?logo=node.js&logoColor=white&style=flat-square)](https://nodejs.org)
[![Socket.io](https://img.shields.io/badge/Socket.io-v4.8.x-010101?logo=socket.io&logoColor=white&style=flat-square)](https://socket.io)
[![Tailwind CSS v4](https://img.shields.io/badge/Tailwind--CSS-v4.1.x-38B2AC?logo=tailwind-css&logoColor=white&style=flat-square)](https://tailwindcss.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-v5.9.x-3178C6?logo=typescript&logoColor=white&style=flat-square)](https://www.typescriptlang.org)
[![MongoDB](https://img.shields.io/badge/MongoDB-v8.19.x-47A248?logo=mongodb&logoColor=white&style=flat-square)](https://www.mongodb.com)

A premium-grade, real-time messaging platform built with the modern MERN stack. It combines a polished user experience, secure cookie-based authentication, resilient WebSocket communication, and media-rich conversations in one cohesive product.

> [!NOTE]
> This project is designed for fast, scalable, and visually refined communication experiences across desktop and mobile devices.

---

## ✨ What Makes It Stand Out

- 🔐 Secure session handling with JWTs stored in an httpOnly cookie.
- ⚡ Instant message delivery through Socket.io rooms and private user channels.
- 💬 Support for both direct messages and group conversations.
- 🟢 Real-time presence indicators for online users.
- 🖼️ Image-sharing flow powered by Cloudinary.
- 🌗 Light/dark mode and responsive UI built with Tailwind CSS and shadcn-style components.

---

## 🛠️ Technology Stack

### Backend
- Node.js + Express 5
- Socket.io for real-time events
- MongoDB + Mongoose
- Passport JWT with cookie extraction
- Zod for strict request validation
- Cloudinary for media storage

### Frontend
- React 19 + TypeScript
- Vite for rapid development
- Zustand for lightweight state
- Axios for API requests
- Tailwind CSS v4 for a modern UI system

---

## 🧭 Architecture Overview

```mermaid
graph TD
    classDef client fill:#0f172a,stroke:#38bdf8,stroke-width:2px,color:#fff;
    classDef backend fill:#1e1b4b,stroke:#818cf8,stroke-width:2px,color:#fff;
    classDef external fill:#1c1917,stroke:#a855f7,stroke-width:2px,color:#fff;
    classDef database fill:#020617,stroke:#22c55e,stroke-width:2px,color:#fff;

    subgraph ClientSpace ["Client"]
        R[React SPA]:::client
        Z[Zustand Store]:::client
        SI[Socket.io Client]:::client
    end

    subgraph BackendRest ["API Layer"]
        G[JWT Guard]:::backend
        C[Controllers & Services]:::backend
        V[Zod Validation]:::backend
    end

    subgraph BackendWS ["Realtime Layer"]
        SE[Socket Rooms]:::backend
        OM[Online Users Map]:::backend
    end

    subgraph Storage ["Data & Media"]
        DB[(MongoDB)]:::database
        CL[Cloudinary]:::external
    end

    R -->|REST| G
    G -->|Validation| V
    V -->|Business Logic| C
    C -->|Read/Write| DB
    R -->|Upload Media| CL
    R <--> SI
    SI <--> SE
    SE --> OM
    SE --> DB
    R --> Z
```

---

## 📁 Project Structure

```text
MERN-RealTime-Messagers-Platform/
├── backend/                # API + Socket.io server
├── client/                 # React frontend app
├── prds/                   # Product requirement documents
└── README.md
```

---

## ⚙️ Quick Start

### 1. Environment configuration

Create the necessary environment files.

#### Backend
```env
PORT=8000
NODE_ENV=development
MONGO_URI=mongodb://localhost:27017/messenger
JWT_SECRET=your_jwt_signing_secret
JWT_EXPIRES_IN=15m
FRONTEND_ORIGIN=http://localhost:5173

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

#### Client
```env
VITE_API_URL=http://localhost:8000
```

### 2. Install and launch

```bash
cd backend
npm install
npm run dev
```

```bash
cd ../client
npm install
npm run dev
```

Then open http://localhost:5173.

---

## 🌐 API Surface

### Authentication

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| POST | /api/auth/register | Create a new account |
| POST | /api/auth/login | Sign in and set the auth cookie |
| POST | /api/auth/logout | Clear the active session |
| GET | /api/auth/status | Verify session validity |

### Users and Chats

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| GET | /api/user/all | List available users |
| POST | /api/chat/create | Start or retrieve a room |
| GET | /api/chat/all | List the current user’s chats |
| GET | /api/chat/:id | Fetch a room and its history |
| POST | /api/chat/message/send | Send a text, image, or reply |

---

## 🔌 Real-Time Events

- chat:join — join a room channel
- chat:leave — leave a room channel
- online:users — broadcast current online user IDs
- chat:new — notify about a new room
- chat:update — refresh preview metadata
- message:new — stream a new message to participants

---

## 📜 Licensing

A commercial license is required for revenue-generating deployments.

- Purchase link: [GiorgiKavtaradze Gumroad](https://giorgikavtaradze.gumroad.com/l/puvbkz)
- Full terms: [GIORGKAVTARADZE-LICENSE.md](GIORGKAVTARADZE-LICENSE.md)

*Last updated: July 2026*