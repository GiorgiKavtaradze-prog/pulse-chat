# 💻 Whop Messenger Client

This client delivers the polished user experience for the Whop messenger platform. It combines a fast React-based interface with real-time socket integration, protected routes, and a modern visual system.

---

## 🚀 Tech Stack
- React 19 + TypeScript
- Vite 7 for fast development
- Zustand for lightweight state
- React Router DOM v7 for navigation
- Tailwind CSS v4 for styling
- Axios and Socket.io-client for data and realtime communication

---

## ⚙️ Development Commands

Run these from the client directory:

| Command | Purpose |
| :--- | :--- |
| npm install | Install dependencies |
| npm run dev | Start the local Vite dev server |
| npm run build | Create a production build |
| npm run lint | Run ESLint checks |
| npm run preview | Preview the production build locally |

---

## 📁 Client Structure

```text
client/src/
├── components/         # UI building blocks
├── hooks/              # Auth and socket hooks
├── layouts/            # Page layouts
├── pages/              # Route-level views
├── routes/             # Protected-route guards
└── types/              # Shared TypeScript types
```

---

## 🔐 Auth and Route Protection
- The app verifies the session through the backend status endpoint.
- Protected routes redirect unauthenticated users to the sign-in screen.

## 🔌 Real-Time Behavior
- The socket layer maintains the live connection to the backend.
- Presence updates, room events, and incoming messages are handled centrally.

## 🌗 UI System
- The interface uses Tailwind CSS v4 and a modern component pattern for consistent visuals.
- Light and dark appearance states are supported through the app shell.

*Last updated: July 2026*
