# Memory

## Project Overview
A MERN Real-Time Messenger Platform supporting direct messages and group chats. See [README.md](file:///d:/add-project/MERN-RealTime-Messagers-Platform/README.md) for setup and [backend/package.json](file:///d:/add-project/MERN-RealTime-Messagers-Platform/backend/package.json) for scripts.

## Tech Stack
- **Backend:** Node.js, Express 5, TypeScript, MongoDB + Mongoose, Passport JWT (cookie-based), Zod validation, Socket.io, Cloudinary images
- **Frontend:** React, Zustand (with persist), Socket.io-client, Axios, Tailwind CSS v4

## Code Style Guidelines
- Use descriptive variable names.
- Follow existing patterns in the codebase exactly — do not invent new patterns.
- Extract complex conditions into meaningful boolean variables.
- Keep services as plain async functions, no classes.
- Controllers must always be wrapped in `asyncHandler` middleware.
- Always use `HTTPSTATUS` constants, never raw status codes.
- Throw `AppError` subclasses (`BadRequestException`, `NotFoundException`, etc.) in services, never return error objects.
- Validate all request bodies/queries with Zod before calling services.
- Prefer `.lean()` for read-only Mongoose queries.
- No try/catch blocks in controllers — `asyncHandler` automatically handles errors.

## Architecture Notes
- **Auth:** JWT stored in httpOnly cookie `accessToken`, not Authorization header.
- **WebSocket Rooms:** Client joins socket room `chat:${chatId}` for real-time messaging, and registers their user ID room `user:${userId}` for private notifications like new chat rooms or update previews.
- **Presence Indicators:** Server maps active user IDs to socket IDs and broadcasts the list of all online user IDs on the `online:users` socket event.
- **Media Uploads:** Images sent in chat are uploaded to Cloudinary, with the secure URL saved in the message's `image` field.

## Common Workflows
- **Building a new resource:** Follow the MVC-ish pattern: validate schema with Zod, handle business logic in services, wrap routes in `asyncHandler` controllers, and mount in `routes/index.ts`.
- **WebSocket Integration:** Use helper functions in [backend/src/lib/socket.ts](file:///d:/add-project/MERN-RealTime-Messagers-Platform/backend/src/lib/socket.ts) to broadcast messages and updates to clients.

*Last updated: July 2026*