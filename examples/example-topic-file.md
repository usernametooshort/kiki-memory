# TaskFlow — Real-time Collaborative Todo App

> **Temporal** | Created: 03-02 | Last modified: 03-20 | Accesses: 8 | SS: VERY HIGH
> Full-stack todo application with real-time sync via WebSocket.

## Architecture

- **Stack**: React 19 + Express 5 + PostgreSQL 16 + Socket.io
- **Deploy**: Docker on prod-server:3000 (frontend) + :3001 (API)
- **Key decisions**:
  - Express over Fastify for middleware ecosystem maturity
  - Socket.io over raw WebSocket for auto-reconnection
  - PostgreSQL over SQLite for concurrent write support

## Key Knowledge [Severity markers where appropriate]

- **[!CRIT]** Search endpoint must use parameterized queries — never string concatenation [03-05]
- **Auth flow**: JWT access token (15min) + refresh token (7d) stored in httpOnly cookie
- **Real-time**: Socket.io rooms per task board, Redis adapter needed for horizontal scaling
- **DB migrations**: Use `node-pg-migrate`, run before container start in docker-entrypoint.sh

## Feature / Module Map

- **Auth**: `/src/middleware/auth.ts` — JWT verification + refresh rotation
- **Tasks API**: `/src/routes/tasks/` — CRUD + search + bulk operations
- **Real-time**: `/src/ws/` — Socket.io event handlers, room management
- **Dashboard**: `/src/pages/dashboard/` — Chart.js analytics, task velocity metrics
- **Search**: `/src/services/search.ts` — Full-text PostgreSQL search with `ts_vector`

## Pitfalls and Traps

- SQL injection in search — use `$1` params, never template literals [03-05, STABLE]
- JWT cached 24h in middleware — must check `exp` claim on every request [03-19, STABLE]
- Docker env file: don't quote values, Docker reads quotes as literal chars [03-02, STABLE]
- Socket.io `connection` event fires before auth middleware — verify token in handshake [03-20, NEW]

## Version History (Brief)

- v1.0.0 (03-02): Initial deployment — CRUD tasks, basic auth
- v1.1.0 (03-05): Security audit — parameterized queries, rate limiting, CORS tightening
- v1.2.0 (03-18): Dashboard redesign + 3 new API endpoints + test coverage to 85%
- v1.3.0 (03-19): Auth token refresh fix + session management improvements
- v2.0.0 (03-20): WebSocket real-time sync (in progress)
