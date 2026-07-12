# Whop Messenger Frontend — Product Requirements Document

## 1. Product Overview
This frontend application provides the user-facing experience for the Whop messenger platform. It delivers a polished chat UI with real-time updates, responsive layout, authentication flow, and rich conversation interactions such as replies and media sharing.

> [!TIP]
> The experience is built around a single-page, stateful interface that feels fast, fluid, and visually consistent across devices.

---

## 2. Product Goals
1. Create a clean and responsive messaging experience for desktop and mobile.
2. Keep the interface reactive to live updates from the backend.
3. Support room-based conversations, direct messages, and group creation.
4. Make replies, status updates, and attachments feel native and intuitive.
5. Provide a polished authentication experience with protected routes.

---

## 3. Technology Stack
- Framework: React 19 + TypeScript
- Tooling: Vite 7
- Routing: React Router DOM v7
- State: Zustand with persistence
- HTTP: Axios with credentials support
- Realtime: Socket.io-client
- UI: Tailwind CSS v4, Lucide icons, Sonner toasts, shadcn-style components

---

## 4. Route Structure
| Route | View | Access |
| :--- | :--- | :--- |
| / | SignIn | Public |
| /sign-up | SignUp | Public |
| /chat | ChatWorkspace | Protected |
| /chat/:chatId | SingleChatRoom | Protected |

---

## 5. Layout and Component Structure
### Core shell
The application is wrapped in the main app shell component and renders a split layout for authenticated chat views:
- Left panel: conversation list, profile actions, room search, and new chat controls
- Right panel: active conversation, message history, and composer UI

### Primary UI modules
- Aside bar for room navigation and user discovery
- Chat header for participant and room context
- Chat body for message rendering and scrolling
- Reply bar for threaded responses
- Footer composer for text input and attachments

---

## 6. State and Event Handling
### Auth state
The authentication store manages the current user profile and session-aware UI state.

### Socket integration
The socket layer listens for:
- online:users for presence updates
- chat:new for new room creation
- chat:update for preview refreshes
- message:new for incoming messages

```mermaid
stateDiagram-v2
    [*] --> Disconnected
    Disconnected --> Connecting : connectSocket()
    Connecting --> Connected : handshake ok
    Connected --> Subscribed : join personal room
    Subscribed --> ActiveChat : join chat room
    ActiveChat --> Subscribed : leave chat room
    Connected --> Disconnected : disconnect / reconnect failure
```

---

## 7. Experience Expectations
- Messages should appear instantly without noticeable delay.
- The active chat should auto-scroll to the latest entry.
- The UI should remain responsive on mobile and desktop.
- Presence indicators should update in near real time.
- Replies and attachments should feel native and visually polished.

*Last updated: July 2026*