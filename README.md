# 📊 TibiaEye Services

> The companion platform for the [TibiaEye Python bot](https://github.com/GGotha/tibiaeye). A full-stack monorepo that receives real-time telemetry from the bot and displays hunt analytics, a live character map, session history, and more.

![Dashboard](readme/dashboard.png)

---

## ✨ Features

### 📡 Real-time Telemetry

The bot streams events continuously. The dashboard updates live via WebSocket — no need to refresh.

| Event | What's tracked |
|-------|---------------|
| Kill | Creature name, position (X/Y/Z), XP gained |
| Loot | Items looted per corpse |
| Death | Timestamp + location |
| Level up | New level reached |
| Refill | Triggered refill cycles |
| Position | Live character coordinates every tick |

### 🗺️ Live Map & Path Replay

Renders the character's current position on the Tibia world map in real time. After a session ends, the **path replay** lets you scrub through the entire route with a timeline slider — useful for debugging stuck points and evaluating hunt efficiency.

### 📈 Analytics

- **XP/h** over time (chart)
- **Kill count** and **loot summary** per session
- **Hunt comparison** — compare two sessions side by side
- **Route analytics** — efficiency per waypoint route

### 🧑 Multi-character Support

Manage multiple characters across different worlds. Switch dashboards per character, view independent session histories, and track each one's performance separately.

### 🔔 Browser Notifications

Get notified instantly when:
- The character **dies**
- **HP is critically low**
- The bot gets **stuck**
- A **level up** happens

### 🔐 Auth & License

- JWT authentication
- License key system (the bot validates its key against the API on startup)
- Subscription management

### 🤖 Discord Integration

Bot events (deaths, level ups, refills) forwarded to a Discord channel via webhook.

### 🛠️ Backoffice (Admin Panel)

Separate admin app for managing users, licenses, subscriptions, and platform-wide analytics.

---

## 🏗️ Architecture

```
tibiaeye-services/
├── apps/
│   ├── landing/       # Next.js 16 — marketing page
│   ├── app/           # React + Vite — player dashboard
│   ├── backoffice/    # React + Vite — admin panel
│   └── api/           # NestJS + Bun — REST API + WebSocket
└── packages/
    ├── ui/            # Shared Shadcn/ui components
    ├── types/         # Shared TypeScript types
    ├── config-typescript/
    └── config-tailwind/
```

### API Modules

| Module | Responsibility |
|--------|---------------|
| `auth` | JWT login, registration |
| `users` | User CRUD |
| `characters` | Character management per user |
| `sessions` | Hunt session lifecycle |
| `events` | Batch ingestion of kill/loot/death events |
| `realtime` | WebSocket — live position + bot status |
| `analytics` | XP/h, kill stats, hunt comparison, heatmap |
| `routes` | Waypoint route storage |
| `license` | License key validation |
| `payments` | Subscription handling |
| `discord` | Webhook integration |
| `admin` | Backoffice endpoints |
| `tibia-data` | Static game data (worlds, creatures) |

### How the Python bot connects

```
Python Bot
  │
  ├─ POST /api/v1/sessions          → opens a session on hunt start
  ├─ POST /api/v1/events/batch      → sends kills, loot, deaths in bulk
  ├─ PATCH /api/v1/sessions/:id     → closes session on stop
  └─ WS   /realtime                 → streams live position every tick
```

---

## 🚀 Setup

**Prerequisites:** Bun 1.1+, Docker

```bash
git clone https://github.com/GGotha/tibia-services.git
cd tibia-services

bun install

cp .env.example .env

docker compose up -d postgres
bun run db:migrate

bun run dev
```

| App | URL |
|-----|-----|
| Landing | http://localhost:3000 |
| Dashboard | http://localhost:3001 |
| Backoffice | http://localhost:3002 |
| API | http://localhost:4000 |

### Commands

| Command | Description |
|---------|-------------|
| `bun run dev` | Start all apps in dev mode |
| `bun run dev:api` | API only |
| `bun run dev:app` | Dashboard only |
| `bun run build` | Production build |
| `bun run lint` | Lint all apps |
| `bun run format` | Format with Biome |
| `bun run docker:dev` | Full stack via Docker |
| `bun run docker:down` | Stop containers |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| API | NestJS, Bun, TypeScript |
| Database | PostgreSQL |
| Real-time | WebSocket (NestJS gateway) |
| Dashboard | React, Vite, Shadcn/ui, Tailwind |
| Map | Leaflet.js |
| Landing | Next.js 16 |
| Monorepo | Turborepo |
| Package manager | Bun |
| Linting/Formatting | Biome |

---

## ⏸️ Project Status

I wanted to keep building this — deeper analytics, stamina-aware character rotation, smarter path heatmaps, and more. But other priorities in life got in the way and I had to pause. I intend to come back to this project and to the broader study of bot engineering, pathfinding algorithms, and computer vision in the future.

The Python bot: [tibiaeye](https://github.com/GGotha/tibiaeye)

---

## 🔗 Related

- [TibiaEye Python Bot](https://github.com/GGotha/tibiaeye) — the bot that feeds data into this platform

---

## 🖼️ Screenshots

<table>
  <tr>
    <td align="center"><img src="readme/livemap.png"/><br><sub><b>Live Map & Path Replay</b></sub></td>
    <td align="center"><img src="readme/sessions.png"/><br><sub><b>Session History</b></sub></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><img src="readme/character.png"/><br><sub><b>Character Management</b></sub></td>
  </tr>
</table>

### 🎬 Live Map in action

![Live Map](https://github.com/user-attachments/assets/5d88f26b-6f87-41de-a52e-0fbac8cc9298)

> *Real-time character position streamed from the bot via WebSocket, rendered on the Tibia world map.*

---

*Part of a study project on computer vision, game automation, and systems engineering.*
