# Project: AI Restaurant V1

A tablet on each table lets a customer press "Start", talk/chat with an AI
assistant that takes the order, and the order appears on the kitchen display (KDS).

## Stack
- Monorepo: /apps/backend, /apps/table, /apps/kitchen, /apps/admin
- Language: TypeScript everywhere (strict mode)
- Backend: NestJS, Prisma, PostgreSQL, Socket.IO
- Frontend: React + Vite + Tailwind CSS (PWA)
- AI: Anthropic Claude API with tool use (@anthropic-ai/sdk)
- Docker + docker-compose for local dev

## Rules
- The AI must NEVER write to the database directly. It can only call
  backend-validated tools: search_menu, add_to_cart, remove_from_cart,
  show_cart, confirm_order.
- Only menu items from the database may be offered. Never invent items or prices.
- Validate all input with class-validator / zod.
- Order status flow: new -> preparing -> ready -> served (+ cancelled).
- Confirming an order must be idempotent (idempotency key).
- UI languages: Uzbek (default), Russian. Use i18n files, no hardcoded strings.
- Write small, typed, testable functions. Add basic unit tests for services.
- No secrets in code; use .env and .env.example.