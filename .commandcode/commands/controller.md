# Controller Scaffolding Guide

Create a new controller for "$1" using the established project conventions.

## Rules
- Wrap every handler in asyncHandler.
- Use HTTPSTATUS constants instead of raw numeric status codes.
- Validate req.body or req.query with the matching Zod schema before calling the service.
- Avoid try/catch blocks; asyncHandler manages errors.
- Return responses in the shape res.status(HTTPSTATUS.X).json({ message, ...data }).

## Output
Generate backend/src/controllers/$1.controller.ts with the same pattern already used in the repository.

*Last updated: July 2026*