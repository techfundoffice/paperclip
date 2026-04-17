# Paperclip - AI Company Control Plane

## Overview
Paperclip is an open-source control plane for autonomous AI companies. It orchestrates teams of AI agents with org charts, hierarchical goals, budgets, governance, and task management.

## Tech Stack
- **Frontend**: React 19, Vite 6, Tailwind CSS 4, TanStack Query, React Router 7
- **Backend**: Node.js 20+, Express.js 5, TypeScript
- **Database**: PostgreSQL (via Drizzle ORM) - uses Replit's managed PostgreSQL
- **Auth**: Better Auth
- **Package Manager**: pnpm (monorepo with pnpm workspaces)

## Project Layout
- `ui/` - React + Vite frontend (port 5000 in dev)
- `server/` - Express.js API server (port 8000 in dev)
- `cli/` - CLI tool (`paperclipai`)
- `packages/db/` - Drizzle ORM schema and migrations
- `packages/shared/` - Shared TypeScript types
- `packages/adapters/` - Agent runtime adapters (Claude, Codex, etc.)
- `packages/plugins/sdk/` - Plugin SDK (must be built before server starts)
- `docs/` - Public documentation (Mintlify)

## Development Setup

### Environment Variables (set via Replit Secrets)
- `PORT=8000` - Backend server port
- `SERVE_UI=false` - Serve UI from Vite dev server separately
- `BETTER_AUTH_SECRET` - Auth secret key
- `PAPERCLIP_ALLOWED_HOSTNAMES` - Replit dev domain for hostname guard
- `PAPERCLIP_MIGRATION_AUTO_APPLY=true` - Auto-apply DB migrations on start

### Workflows
- **Backend Server**: `pnpm --filter @paperclipai/server dev` (port 8000)
- **Start application**: `pnpm --filter @paperclipai/ui dev` (port 5000, webview)

The Vite dev server proxies `/api/*` requests to the backend at `localhost:8000`.

### Important Notes
- The `packages/plugins/sdk` package must be built before the server starts: `pnpm --filter @paperclipai/plugin-sdk build`
- The `packageManager` field in `package.json` was updated to `pnpm@10.26.1` to match the installed version
- Vite config sets `host: "0.0.0.0"` and `allowedHosts: true` for Replit proxy compatibility
- The server's hostname guard allows the Replit dev domain via `PAPERCLIP_ALLOWED_HOSTNAMES`

## Architecture
- The server runs in `local_trusted` deployment mode by default (no auth required locally)
- Uses embedded PostgreSQL by default if no `DATABASE_URL` is set; Replit's managed PostgreSQL is used when `DATABASE_URL` is available
- Agents communicate via adapters (claude-local, codex-local, cursor-local, etc.)
- Plugin system allows extending Paperclip functionality
