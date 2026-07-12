# Engineering Playbook

## Project Overview
This repository contains a modern MERN-based real-time messenger platform with direct messaging, group chats, presence awareness, and media sharing. Use [README.md](README.md) as the entry point and [backend/package.json](backend/package.json) for runtime scripts.

## Core Architecture
- Backend: Node.js, Express 5, TypeScript, MongoDB, Mongoose, Passport JWT, Zod, Socket.io, Cloudinary
- Frontend: React, Zustand, Socket.io-client, Axios, Tailwind CSS v4

## Implementation Standards
- Prefer descriptive, explicit variable names.
- Follow the existing project patterns exactly rather than introducing new conventions.
- Extract complex conditions into named boolean flags for readability.
- Keep services as plain async functions; avoid class-based service patterns.
- Wrap every controller in the asyncHandler middleware.
- Use HTTPSTATUS constants instead of raw numeric status codes.
- Throw AppError subclasses from services rather than returning error objects.
- Validate request bodies and queries with Zod before invoking services.
- Use .lean() for read-only Mongoose queries.
- Do not add try/catch blocks in controllers; asyncHandler handles failure propagation.

## Architectural Notes
- Authentication uses JWTs stored in an httpOnly cookie named accessToken.
- Socket clients join chat rooms with the format chat:${chatId} and personal notification rooms with user:${userId}.
- Presence is tracked by mapping active user IDs to socket IDs and broadcasting the current list via online:users.
- Images are uploaded to Cloudinary and their secure URLs are stored on the message record.

## Recommended Workflow
1. Validate request shape with Zod.
2. Keep business logic in services.
3. Build controllers around asyncHandler.
4. Mount new routes in the central router index.
5. Reuse socket helpers for broadcast logic whenever possible.

## Collaboration Notes
- Keep changes small, focused, and consistent with the surrounding code.
- Prefer composability and reuse over duplication.
- When introducing a new feature, align the API, validation, service, and socket flow together.

*Last updated: July 2026*