# Diet Planner

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?logo=prisma&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

A full-stack meal and calorie tracker. Enter your profile once and the app works out your BMI and a
daily calorie target, then logs meals against it in a SQLite database through Next.js API routes.

[CONFIRM: add `docs/screenshot.png` and reference it here]

## Features

- **Profile:** name, age, height, weight, goal (lose, maintain or gain weight) and activity level
- **BMI** with a plain-language range
- **Daily calorie target** from the Mifflin-St Jeor equation, scaled by activity level
  (1.2 / 1.55 / 1.725) and adjusted by ±300 kcal for the goal
- **Meal log:** add meals with type, calories and protein; totals update against the target
- **Persistence:** profile and meals are stored in SQLite through Prisma

## Architecture

```mermaid
flowchart LR
  UI["app/page.tsx<br/>(client component)"] -->|fetch| API["Route handlers<br/>/api/profile · /api/meals"]
  API --> ORM[Prisma Client]
  ORM --> DB[(SQLite)]
```

| Layer | Technology |
|---|---|
| UI | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 |
| API | Next.js route handlers |
| Data | Prisma 6, SQLite |

## Run locally

Requires Node.js 20 or later.

```bash
npm install
cp .env.example .env              # sets DATABASE_URL="file:./dev.db"
npx prisma migrate deploy         # creates prisma/dev.db from the migrations
npm run dev                       # http://localhost:3000
```

Other scripts: `npm run lint`, `npm run build` (runs `prisma generate` first), `npm start`.

## API

| Method | Path | Body | Result |
|---|---|---|---|
| `POST` | `/api/profile` | `name, age, height, weight, goal, activityLevel` | Creates or updates the profile |
| `GET` | `/api/meals` | none | `{ meals }`, newest first (empty until a profile exists) |
| `POST` | `/api/meals` | `name, type, calories, protein` | Adds a meal; `400` if there is no profile yet |

## Data model

| Model | Fields |
|---|---|
| `User` | name, age, height (cm), weight (kg), goal, activityLevel, createdAt |
| `Meal` | name, type, calories, protein (g), date, user |
| `WaterIntake` | amount, date, user (in the schema; no UI yet) |

## Project structure

```
app/
  page.tsx               UI and calorie/BMI logic
  api/profile/route.ts   profile endpoint
  api/meals/route.ts     meal endpoints
lib/prisma.ts            shared Prisma client (reused across hot reloads)
prisma/
  schema.prisma          data model
  migrations/            SQL migrations
```

## Known limitations

- **Single user.** The API always uses the first profile in the database and there is no sign-in, so it is
  meant to run locally for one person.
- The calorie formula uses the Mifflin-St Jeor constant for men (+5) for everyone, because the profile
  has no sex field. Targets for women come out about 166 kcal high.
- Input is checked for presence only; there is no range or type validation yet.
- No automated tests yet.
- This is a learning project, not medical advice.

## Roadmap

- Sex field and the matching formula constant
- Water-intake tracking UI (the table already exists)
- Input validation with a schema library, and API tests
- Authentication and per-user data

## License

[CONFIRM: choose a licence, e.g. MIT]
