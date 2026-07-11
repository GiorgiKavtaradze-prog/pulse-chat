# Whop Messenger Frontend — Product Requirements Document (PRD)

---

## 🧭 Product Overview

A Single Page Application (SPA) client interface for the **Whop Real-Time Messenger Platform**. It implements a reactive chat UI, utilizing WebSockets for instant message streaming, presence indicators (online/offline badges), thread replies, and group creations.

---

## 🎯 Core Product Goals

1. **Clean Responsive Design** — Multi-column layout adapting cleanly across desktop, tablet, and mobile screens.
2. **Instant Event Reactions** — Ensure all incoming messages, new chat invitations, and user presence changes update the UI state immediately.
3. **Smooth Scroll Engine** — Automatic scrolling to the bottom of the chat window when sending or receiving messages.
4. **Rich Context Features** — Provide support for thread message replies and drag-and-drop or select file uploads.

---

## 🛠️ Technology Stack

- **Framework:** React 19 (TypeScript)
- **Tooling:** Vite 7
- **Routing:** React Router DOM v7
- **Client State:** Zustand (with storage persistence)
- **HTTP Client:** Axios (configured with `withCredentials: true` to auto-pass cookies)
- **Real-Time Client:** Socket.io-client
- **UI & Animations:** Tailwind CSS v4, Lucide React Icons, Sonner toast alerts, Custom shadcn/ui components

---

## 🛣️ Application Route Layout

| Route | View | Description | Access Level |
| :--- | :--- | :--- | :--- |
| `/` | `SignIn` | Login screen with navigation toggle to register | Public |
| `/sign-up` | `SignUp` | Registration screen for new accounts | Public |
| `/chat` | `ChatWorkspace` | Messenger sidebar panel and conversation workspace | Protected |
| `/chat/:chatId` | `SingleChatRoom` | Active room stream, message bubbles, replies, and text area footer | Protected |

---

## 🎨 Layout and Components Structure

### 📱 1. Core Layout Structure
The application structure is wrapped in the [app-wrapper.tsx](file:///d:/add-project/MERN-RealTime-Messagers-Platform/client/src/components/app-wrapper.tsx) component. In the protected `/chat` views, a horizontal split is rendered:
- **Left Column (Aside Bar, 320px):** Handles search, profile avatar controls, and conversation lists.
- **Right Column (Main workspace):** Shows an empty state graphic when no chat is active, or the message list panel for the active room.

---

### 🗂️ 2. Aside Bar Component (`components/aside-bar.tsx`)
Displays user contacts and active message threads.
- **Header Section:** Display logged-in user details, light/dark mode switch, logout button, and a "New Chat" button.
- **New Chat Popover (`newchat-popover.tsx`):**
  - Displays user search input.
  - Fetches contacts using the `GET /api/user/all` service.
  - Lists users with quick select tags to launch 1-on-1 or multi-user Group Chats.
- **Room List (`chat-list.tsx` & `chat-list-item.tsx`):**
  - Displays a scrollable list of rooms.
  - Shows recipient name, avatar, online indicator badge, and a snippet of the `lastMessage` (updated in real-time).
  - Highlights the active room.

---

### 💬 3. Chat Window Workspace (`pages/chat/chatId/index.tsx`)
Active conversation panel containing three primary blocks:
- **Chat Header (`chat-header.tsx`):** Displays chat metadata, contact names, group indicators, and status indicators (e.g. "Online" status check).
- **Chat Body (`chat-body.tsx` & `chat-body-message.tsx`):**
  - A scrollable list of message bubbles.
  - Senders' bubbles align to the right (primary theme color), and incoming bubbles align to the left.
  - Displays text content, uploaded images, and custom reply blocks (rendered if `message.replyTo` is populated).
  - Automatically scrolls to the bottom on component load or on new message arrival.
- **Reply Action Bar (`chat-reply-bar.tsx`):**
  - Displays when a user selects "Reply" from a message bubble context.
  - Anchors above the input field, showing the targeted sender's name and message preview with a clear cancel button.
- **Chat Footer Input (`chat-footer.tsx`):**
  - Contains text input field, attachment icon (converts images to base64, then initiates API dispatch), emoji selectors, and send button.

---

## ⚡ Client State & Socket Integration

The client uses two primary stores:

### 🔐 1. Auth Store (`hooks/use-auth.ts`)
- Keeps user state synced.
- Stores user profile profile objects or `null`.

### 🔌 2. Socket Store (`hooks/use-socket.ts`)
Controls connection loops and events.
- **On Connect:** Initialises `socket.io-client` connection. Sets up listeners.
- **`online:users` Event:** Populates the `onlineUsers` array in store state to drive the online green badges.
- **`chat:new` Event:** Listens for newly created channels and prepends them to the sidebar list.
- **`chat:update` Event:** Updates room previews (updates lastMessage block) and shifts the room item to the top of the sidebar.
- **`message:new` Event:** Listens for incoming message payloads. If `message.chatId` matches the open room, it appends the message to the active message array.

#### 🔌 Client Socket Lifecycle State Diagram

The following state machine diagram illustrates the connection lifecycle and event subscription flow on the client side:

```mermaid
stateDiagram-v2
    [*] --> Disconnected
    Disconnected --> Connecting : connectSocket()
    Connecting --> Connected : Socket Handshake OK
    Connected --> Subscribed : Join personal room "user:userId"
    Subscribed --> ActiveChat : Join room "chat:chatId" (chat:join)
    ActiveChat --> Subscribed : Leave room "chat:chatId" (chat:leave)
    Connected --> Disconnected : disconnectSocket() / Connection Lost
    
    state Connected {
        [*] --> Idle
        Idle --> UpdateOnlineUsers : Listen "online:users"
        Idle --> PrependNewChat : Listen "chat:new"
        Idle --> UpdateRoomPreview : Listen "chat:update"
    }
    
    state ActiveChat {
        [*] --> IdleChat
        IdleChat --> AppendMessage : Listen "message:new"
        IdleChat --> ScrollToBottom : Auto-scroll event
    }
```

*Last updated: July 2026*