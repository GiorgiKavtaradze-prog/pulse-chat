# 💻 Whop Messenger Client

The React frontend client for the Whop Real-Time Messenger Platform. Powered by React 19, Vite, Tailwind CSS v4, Zustand, and Socket.io-client.

---

## 🚀 Technology Stack

- **Framework:** React 19 & TypeScript
- **Bundler:** Vite 7 (for hot module reloading)
- **State Management:** Zustand 5 (for light client-side authentication states and active socket connections)
- **Routing:** React Router DOM v7
- **Styling:** Tailwind CSS v4 + Radix UI Primitives + Lucide React Icons
- **HTTP Client:** Axios
- **Real-Time Integration:** Socket.io-client v4

---

## ⚙️ Development Scripts

Run the following commands inside the `client/` directory:

| Command | Action |
| :--- | :--- |
| `npm install` | Install all required dependencies |
| `npm run dev` | Launch local Vite development server (`http://localhost:5173`) |
| `npm run build` | Compile and bundle production application files |
| `npm run lint` | Inspect code for ESLint errors |
| `npm run preview` | Run production bundle locally for previewing |

---

## 📂 Source Code Architecture

```
client/src/
├── components/          # UI components
│   ├── chat/           # Chat layout (messages, header, input footer, reply bars)
│   ├── logo/           # App branding assets
│   ├── ui/             # Core UI atoms (buttons, inputs, dialogs, sheets)
│   ├── app-wrapper.tsx # Global theme provider & wrapper
│   ├── aside-bar.tsx   # Sidebar containing conversation rooms
│   └── empty-state.tsx # Empty panels for unselected rooms
├── hooks/              # Zustand hooks & listeners
│   ├── use-auth.ts     # Auth states & modal toggles
│   └── use-socket.ts   # WebSocket connection hooks
├── layouts/            # Navigation grids
├── pages/              # Primary route entries
│   ├── auth/           # Login & Registration screens
│   └── chat/           # Chat list & message streams
├── routes/             # Authentication & protection route guards
└── types/              # TypeScript typings
```

---

## 🔑 Key Client Systems

### 🔐 Authentication Flow & Route Protection
The client handles authentication using a cookie-based approach. The route guards:
- Check `/api/auth/status` on mount to synchronize the user profile.
- Restrict `/chat` and `/chat/:chatId` to logged-in users, redirecting guests to the login page (`/`).

### 🔌 Real-Time WebSocket Synchronization (`hooks/use-socket.ts`)
- Configures a connection to the backend server URL.
- Automatically handles reconnection and offline detection.
- Subscribes to the `online:users` socket event to map which active users are online in real-time.

### 🌗 Styling & Theme Provider
Utilizes Tailwind CSS v4 styling structures and shadcn templates. Themes (Light/Dark) are persistent and handled via `next-themes` wrappers.

*Last updated: July 2026*
