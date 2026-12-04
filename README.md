# AI Restaurant V1

Monorepo for the AI Restaurant V1 applications. This repository contains the
initial project structure only; product features have not been implemented.

## Requirements

- Node.js 20.19+ and npm 10+
- Docker with Docker Compose

## Getting started

1. Copy the root environment template:

   ```sh
   cp .env.example .env
   cp apps/backend/.env.example apps/backend/.env
   ```

2. Start PostgreSQL:

   ```sh
   docker compose up -d postgres
   ```

3. Install dependencies and generate the Prisma client:

   ```sh
   npm install
   npm run db:generate
   ```

4. Start any application in a separate terminal:

   ```sh
   npm run dev:backend
   npm run dev:table
   npm run dev:kitchen
   npm run dev:admin
   ```

The backend listens on `http://localhost:3000`; the Vite apps print their local
URLs when started. The table app is configured as a PWA.

## Workspace commands

| Command               | Description                   |
| --------------------- | ----------------------------- |
| `npm run build`       | Build all workspaces          |
| `npm run lint`        | Lint all workspaces           |
| `npm run typecheck`   | Type-check all workspaces     |
| `npm run db:generate` | Generate the Prisma client    |
| `npm run db:migrate`  | Apply local Prisma migrations |

Use `npm run dev:<name>` for `backend`, `table`, `kitchen`, or `admin`.

## Project layout

- `apps/backend` — NestJS, Prisma, PostgreSQL, and Socket.IO dependencies
- `apps/table` — React, Vite, Tailwind CSS, and PWA setup
- `apps/kitchen` — React, Vite, and Tailwind CSS setup
- `apps/admin` — React, Vite, and Tailwind CSS setup

Each app has an `.env.example` for its app-specific configuration.
