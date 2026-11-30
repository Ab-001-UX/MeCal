# MeCal — Project Guidelines & Rules

MeCal is a localized calorie and nutrition tracking web application tailored for African diets, lifestyle contexts, and wellness habits.

## Core Rules & Architecture
- **Architecture**: The client handles UI/UX; the server handles business logic, database queries, and external APIs. See [.agent/rules/architecture.md](file:///c:/Users/MONSURAT/OneDrive/Desktop/MeCal/.agent/rules/architecture.md).
- **Code Style**: JavaScript ESNext only (no TypeScript), React 18, functional components, CSS Modules only. See [.agent/rules/code-style.md](file:///c:/Users/MONSURAT/OneDrive/Desktop/MeCal/.agent/rules/code-style.md).
- **Design System**: Strict 8pt grid, mobile-first (375px base), calm/supportive aesthetic, CSS tokens from `client/src/styles/tokens.css`. See [.agent/rules/design-system.md](file:///c:/Users/MONSURAT/OneDrive/Desktop/MeCal/.agent/rules/design-system.md).
- **Security & Data Isolation**: JWT in HTTP-only cookies, bcrypt hashing, strictly scoped queries by `userId`. Never leak API keys. See [.agent/rules/security.md](file:///c:/Users/MONSURAT/OneDrive/Desktop/MeCal/.agent/rules/security.md).

## Available Workspace Skills
- `camera-image-upload`: Food scanning and image capture flow.
- `component-builder-skill`: Guide for building reusable React UI components.
- `db-migration-runner`: Safe database migrations with Prisma v5.
- `gemini-app-integration`: AI food detection & meal recommendations via Gemini 1.5 Flash.
- `offline-first`: IndexedDB offline sync queue for tracking meals, hydration, and steps.
