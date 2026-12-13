# GramGains Backend API

> [!WARNING]
> **Not in Production — Backend Migrated**
>
> This repository (`gramgains-backend`) is **no longer in production** and is maintained for historical reference only.
>
> All active backend development and production deployments have moved to **`gainsmap-backend`**:
> - **GitHub Repository:** [https://github.com/purab107/gainsmap-backend](https://github.com/purab107/gainsmap-backend)
> - **Local Workspace Path:** `D:\Projects\gainsmap\gainsmap-backend`

---

A calorie tracking, nutrition management, and adaptive metabolic backend service designed specifically for the Indian dietary context. Built with Node.js, Express, PostgreSQL, and Prisma ORM.

## Table of Contents

- [Project Overview](#project-overview)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Database Design](#database-design)
- [Core Features](#core-features)
- [API Reference](#api-reference)
- [Adaptive Metabolic System](#adaptive-metabolic-system)
- [Environment Variables](#environment-variables)
- [Getting Started](#getting-started)
- [Available Scripts](#available-scripts)
- [Development Workflow](#development-workflow)
- [Testing](#testing)
- [Production Considerations](#production-considerations)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

---

## Project Overview

GramGains Backend is a modular monolithic Node.js/Express application that serves as the core API and data layer for the GramGains calorie tracking platform. It specialises in Indian food databases with support for vernacular language aliases, regional food prefixes, and culturally relevant nutritional tracking.

Key capabilities include:
- A custom two-phase food search engine with relevance-based ranking and barcode lookup
- Daily meal, water, and body-weight logging with macro calculations
- Longitudinal nutrition analytics, adherence heatmaps, and trend reporting
- An 8-phase adaptive metabolic engine for evidence-based calorie target adjustments
- Data quality audit pipelines for nutritional plausibility and duplicate detection

---

## Technology Stack

| Layer | Technology |
|---|---|
| **Runtime** | Node.js (v18+) |
| **Framework** | Express.js (`^4.18.3`) |
| **Database** | PostgreSQL (v14+) |
| **ORM** | Prisma (`^5.22.0`) |
| **Authentication** | Better Auth (`^1.7.4`) |
| **Media Storage** | Cloudinary (`^2.11.0`) + Multer (`^2.4.0`) |
| **Data Import** | SheetJS / `xlsx` (`^0.18.5`) |
| **Testing** | Node.js built-in test runner (`node --test`) |
| **Dev Tooling** | Nodemon |

---

## Architecture

The backend follows a modular monolithic architecture organised around domain modules:

```text
gramgains-backend/
├── prisma/
│   ├── schema/                # Multi-file Prisma schema definitions
│   │   ├── schema.prisma      # Datasource and generator configuration
│   │   ├── auth.prisma        # Users, sessions, and auth accounts
│   │   ├── profile.prisma     # User profiles, goals, metabolic targets, weight logs
│   │   ├── food.prisma        # Food items, nutrition data, serving sizes
│   │   ├── meal.prisma        # Meal logs and saved meals
│   │   ├── activity.prisma    # Activity and water logging
│   │   └── social.prisma      # Social features (favourites)
│   ├── seed.js                # Database seed script
│   ├── indb-import.js         # INDB dataset importer
│   └── openfoodfacts-import.js# Open Food Facts dataset importer
├── scripts/                   # Standalone audit, benchmark, and analysis scripts
├── src/
│   ├── app.js                 # Express app, CORS, Better Auth, middleware, routes
│   ├── server.js              # HTTP server entry point
│   ├── config/
│   │   ├── auth.js            # Better Auth configuration
│   │   └── db.js              # Prisma client instance
│   ├── middlewares/
│   │   └── auth.js            # Authentication middleware (requireAuth)
│   ├── modules/               # Domain modules
│   │   ├── adaptive/          # 8-phase adaptive metabolic system & algorithms
│   │   ├── analytics/         # Overview, trends, and pattern analytics
│   │   ├── dashboard/         # Daily summary and adherence heatmaps
│   │   ├── food/              # Food database, barcode lookup, and search engine
│   │   ├── profile/           # User profiles, email check, metabolic targets
│   │   ├── saved-meals/       # Reusable saved meal templates
│   │   ├── tracker/           # Meal, water, and weight logging
│   │   └── upload/            # Meal image uploads via Multer & Cloudinary
│   ├── audit/                 # Food & fruit data quality audit framework
│   └── scripts/               # Internal maintenance scripts (e.g. snapshot recalculation)
├── test/                      # Unit & integration tests (adaptive, search, audit)
├── .env.example               # Environment variable template
└── package.json
```

### Module Structure

Each domain module follows a consistent three-file pattern:
- **`{module}.routes.js`** — Express router definitions and route-level middleware
- **`{module}.controller.js`** — Request parsing, validation, and HTTP response formatting
- **`{module}.service.js`** — Business logic and Prisma database operations

---

## Database Design

### PostgreSQL with Prisma ORM

The schema is split across multiple files under `prisma/schema/` for maintainability:

| File | Purpose |
|---|---|
| `schema.prisma` | Database connection (`DATABASE_URL`, optional `DIRECT_URL`) and generator config |
| `auth.prisma` | User authentication and session management |
| `profile.prisma` | User profiles, goals, metabolic targets, goal history, and weight logs |
| `food.prisma` | Food items, nutritional profiles, and serving size conversions |
| `meal.prisma` | Meal logs and saved meals |
| `activity.prisma` | Activity and water logging |
| `social.prisma` | Social features (favourites) |

### Schema Highlights

- **ACID compliance** via PostgreSQL with foreign keys and cascade rules
- **Soft delete** on food items (`deletedAt` field) for non-destructive data recovery
- **Pre-calculated metabolic fields** (`bmr`, `tdee`, `targetCalories`, `targetProtein`, `targetCarbs`, `targetFat`, `targetFiber`) stored directly on `UserProfile`
- **Native PostgreSQL arrays** (`String[]`) for multi-language food `aliases`
- **Strategic indexes** on `userId`, `date`, `foodId`, `layer`, `brand`, and `category`
- **Unique constraints** on user email, `userId + date` for weight logs, and food barcodes
- **Typed enums** for `MealType`, `ActivityLevel`, `Goal`, `Gender`, and `FoodSource`

### Design Trade-offs

- **Two-phase food search (DB + JS):** A broad PostgreSQL `ILIKE` query retrieves up to 2,000 candidates, which are then ranked by a custom JavaScript relevance engine (`src/modules/food/food-search.engine.js`). This avoids extra search infrastructure while supporting ~14K food items with domain-specific Indian-language prefix stripping, brand constraint detection, and layer-hierarchy preference. At much larger scale, PostgreSQL native full-text search (`tsvector`/`tsquery`) is the natural upgrade path.
- **Explicit soft-delete filtering:** Queries reading food items filter on `deletedAt: null` in application/service code rather than via a global Prisma middleware.
- **Array aliases:** Storing `aliases` as `String[]` enables simple array matching, while element-level constraints (e.g., max alias length) are enforced in application code.

---

## Core Features

### Food Database & Search
- **Multi-source database:** IFCT 2017, INDB, Open Food Facts, and user-created entries
- **Custom relevance engine:** Token-based scoring with Indian-language prefix stripping (`"H. Kela"` → `"kela"`), brand constraint detection, and tier-based ranking
- **Barcode fast path:** Direct barcode lookup before falling back to text search
- **Three-layer hierarchy:** Layer 1 (raw ingredients) → Layer 2 (prepared recipes) → Layer 3 (branded products)
- **Serving size management:** Multiple units per food with gram-weight conversion

### User Management & Onboarding
- **Authentication:** Email/password authentication and session management via Better Auth
- **Profile system:** Personalised metrics based on age, gender, height, weight, and activity level
- **Goal setting:** Weight loss, maintenance, bulking, and body recomposition (`RECOMP`)
- **Metabolic calculations:** BMR and TDEE computed using the Mifflin-St Jeor equation

### Meal, Water & Weight Tracking
- **Daily meal logging:** Breakfast, lunch, dinner, and snacks with per-entry macro calculations
- **Water tracking:** Daily water intake logging and deletion
- **Weight tracking:** Daily weight logs with outlier exclusion toggling (`exclude` flag) for adaptive smoothing

### Analytics & Dashboard
- **Daily summary:** Calorie and macro consumption compared against personal targets
- **Adherence heatmap:** Configurable multi-day adherence overview
- **Deep analytics:** Overview, multi-week trends, and eating pattern insights (`/api/analytics/*`)

### Saved Meals & Media Uploads
- **Saved meals:** Create reusable meal templates and log all items to the tracker in one request
- **Image uploads:** Authenticated meal image upload endpoint (`POST /api/upload/image`) using Multer memory storage (5 MB limit; JPEG, PNG, WEBP, GIF) backed by Cloudinary

### Data Quality & Audit
- **Audit framework** in `src/audit/` for nutritional plausibility checks, Indian staple rules (raw vs. cooked), similarity-based duplicate detection, and fruit reference benchmarking

---

## API Reference

All endpoints are prefixed with `/api`.

### Authentication
Better Auth handles all authentication routes and accepts **all HTTP methods**:
```text
ALL /api/auth/*
```

### Health Check *(public)*
```text
GET /api/health
```

### Food *(public)*
```text
GET  /api/food/search?q={query}&layer={1-3}&category={category}&limit={50}&page={1}
GET  /api/food/barcode/:barcode
GET  /api/food/:id
POST /api/food
```

### Profile
```text
POST /api/profile/check-email        # Public
GET  /api/profile                    # Authenticated
PUT  /api/profile                    # Authenticated
```

### Tracker *(authenticated)*
```text
GET    /api/tracker/daily?date={YYYY-MM-DD}
GET    /api/tracker/recent-foods
POST   /api/tracker/log
PUT    /api/tracker/log/:id
DELETE /api/tracker/log/:id

GET    /api/tracker/water
POST   /api/tracker/water
DELETE /api/tracker/water/:id

GET    /api/tracker/weight
POST   /api/tracker/weight
PUT    /api/tracker/weight/:id/exclude
DELETE /api/tracker/weight/:id
```

### Dashboard *(authenticated)*
```text
GET /api/dashboard/summary?date={YYYY-MM-DD}
GET /api/dashboard/heatmap?days={90}
```

### Analytics *(authenticated)*
```text
GET /api/analytics/overview
GET /api/analytics/trends
GET /api/analytics/patterns
```

### Adaptive Metabolic System *(authenticated)*
```text
GET  /api/adaptive/status
GET  /api/adaptive/check-in?force={true|false}
POST /api/adaptive/check-in/apply
GET  /api/adaptive/goal-history?limit={20}
```

### Saved Meals *(authenticated)*
```text
GET    /api/saved-meals
GET    /api/saved-meals/:id
POST   /api/saved-meals
PUT    /api/saved-meals/:id
DELETE /api/saved-meals/:id
POST   /api/saved-meals/:id/log
```

### Media Upload *(authenticated)*
```text
POST /api/upload/image               # multipart/form-data (field: "image", max 5 MB)
```

### Standard Response Formats

**Success**
```json
{
  "success": true,
  "data": {}
}
```

**Error**
```json
{
  "success": false,
  "message": "Human-readable description",
  "error": "Detailed error message"
}
```

**Paginated**
```json
{
  "success": true,
  "count": 50,
  "total": 1500,
  "page": 1,
  "limit": 50,
  "data": []
}
```

---

## Adaptive Metabolic System

The adaptive metabolic system implements an 8-phase loop to recommend evidence-based calorie target adjustments from real-world weight and intake logs.

### Adaptive Loop Phases

1. **Collect** — Gather raw weight logs, meal logs, activity logs, and profile data
2. **Validate** — Filter valid food days, valid weight days, and daily intakes
3. **Smooth** — Apply Holt's linear exponential smoothing to body-weight data
4. **Measure** — Estimate observed TDEE and rate of weight change
5. **Assess Evidence** — Evaluate logging density, sample sufficiency, and confidence
6. **Calculate Recommendation** — Compute proportional calorie adjustment
7. **Explain** — Attach structured reason codes and human-readable explanations
8. **Await Confirmation** — Return structured check-in output for user approval

### Reason Codes

| Reason Code | Description |
|---|---|
| `TREND_BELOW_TARGET` | Weight loss exceeds target rate; calorie increase recommended |
| `TREND_ABOVE_TARGET` | Weight gain exceeds target rate; calorie decrease recommended |
| `TREND_ON_TARGET` | Progress is on track; no change needed |
| `INSUFFICIENT_DATA` | Not enough data for recommendation (< 7 days) |
| `LOW_ADHERENCE` | Logging frequency too low for reliable adaptation |
| `COOLDOWN_ACTIVE` | Recent adjustment applied; waiting 14-day cooldown |
| `KEEP_CURRENT_TARGET` | Evidence not sufficient for change; maintaining current targets |
| `MAINTENANCE_IN_BAND` | Weight stable within maintenance tolerance (±0.1 kg/week) |
| `RECOMP_INSUFFICIENT_SIGNALS` | `RECOMP` mode lacks sufficient multi-signal data |

### Evidence Status Levels

| Evidence Status | Criteria | Recommendation Ready |
|---|---|---|
| `INSUFFICIENT` | < 7 food days or < 3 weight days | No |
| `CALIBRATING` | 7–13 food days | No |
| `LOW_ADHERENCE` | < 50% logging density | No |
| `READY` | ≥ 21 food days, ≥ 10 weight days, ≥ 60% density | Yes |

### Key Algorithm Constants

- **`CALORIES_PER_KG`**: `7700` kcal/kg
- **`ADJUSTMENT_COOLDOWN_DAYS`**: `14` days
- **`MAINTENANCE_TOLERANCE_KG_PER_WEEK`**: `0.1` kg/week
- **`TREND_WINDOW_DAYS`**: `21` days
- **`EVALUATION_DAYS`**: `28` days
- **`MAX_WEEKLY_ADJUSTMENT_KCAL`**: `150` kcal (proportional tiers: 75 / 100 / 150)

### Implementation Files

| File | Purpose |
|---|---|
| `src/modules/adaptive/adaptiveLoop.js` | Formalised 8-phase adaptive loop |
| `src/modules/adaptive/adaptive.service.js` | Service layer wrapper |
| `src/modules/adaptive/algorithms/energyBalance.js` | Weight-velocity to energy conversion |
| `src/modules/adaptive/algorithms/calorieCalculator.js` | Centralised calorie calculations |
| `src/modules/adaptive/algorithms/weightSmoothing.js` | Holt's linear exponential smoothing |
| `src/modules/adaptive/algorithms/confidenceModel.js` | Bayesian confidence and evidence evaluation |
| `src/modules/adaptive/algorithms/expenditureSolver.js` | TDEE calculation and safety floors |
| `src/modules/adaptive/algorithms/adherenceEvaluator.js` | Logging adherence evaluation |
| `src/modules/adaptive/algorithms/recompEvaluator.js` | `RECOMP` goal mode evaluation |
| `src/modules/adaptive/algorithms/activityEvaluator.js` | Activity consistency evaluation |

---

## Environment Variables

Copy `.env.example` to `.env` and configure the following variables:

```env
# Server
PORT=5000
NODE_ENV=development

# Database
DATABASE_URL="postgresql://user:password@localhost:5432/gramgains?schema=public"

# Supabase / pooled connections (optional - needed for Prisma in serverless environments)
# DIRECT_URL="postgresql://user:password@host:5432/postgres"

# Authentication
BETTER_AUTH_SECRET="your-secret-key-change-in-production"
BETTER_AUTH_URL="http://localhost:5000"

# CORS
FRONTEND_URL="http://localhost:3000"

# Cloudinary (Meal Image Uploads)
CLOUDINARY_CLOUD_NAME="your-cloud-name"
CLOUDINARY_API_KEY="your-api-key"
CLOUDINARY_API_SECRET="your-api-secret"
```

---

## Getting Started

### Prerequisites

- **Node.js** v18+
- **PostgreSQL** v14+
- **npm**

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd gramgains-backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   ```bash
   cp .env.example .env
   # Update .env with your PostgreSQL, Better Auth, and Cloudinary credentials
   ```

4. **Set up the database**
   ```bash
   # Generate Prisma client
   npm run prisma:generate

   # Push schema to database (schema-push mode)
   npm run prisma:push

   # Seed initial data (optional)
   npm run prisma:seed
   ```

5. **Start the development server**
   ```bash
   npm run dev
   ```
   The API will be available at `http://localhost:5000` (health check at `GET /api/health`).

---

## Available Scripts

| Script | Description |
|---|---|
| `npm run dev` | Start development server with hot reload (`nodemon`) |
| `npm start` | Start production server (`node src/server.js`) |
| `npm run build` | Generate Prisma client |
| `npm run prisma:generate` | Regenerate Prisma client after schema changes |
| `npm run prisma:push` | Push schema changes directly to PostgreSQL |
| `npm run prisma:seed` | Seed database with initial data |
| `npm run import:off` | Import Open Food Facts dataset (`prisma/openfoodfacts-import.js`) |
| `npm run audit:food` | Run food database quality audit |
| `npm run audit:food:strict` | Run strict food database quality audit |
| `npm run audit:fruits` | Run fruit database reference benchmark audit |
| `npm test` | Run adaptive metabolic system test suite |
| `npm run test:adaptive` | Run all adaptive system & phase tests |
| `npm run test:audit` | Run audit rule unit tests |
| `npm run test:search` | Run food search engine tests |
| `npm run benchmark:search` | Benchmark food search performance |
| `npm run analyze:logging` | Run food logging behaviour analysis script |
| `npm run investigate:liquids` | Run liquid food unit investigation script |

> **Note:** To import INDB data, run `node prisma/indb-import.js` directly.

---

## Development Workflow

### Database Schema Changes
1. Edit the relevant schema file in `prisma/schema/`.
2. Run `npm run prisma:generate` to update the Prisma client.
3. Run `npm run prisma:push` to sync changes to PostgreSQL.

> This project uses `prisma db push` (schema-push mode) rather than `prisma migrate`.

### Adding a New Module
1. Create a directory in `src/modules/<module-name>/`.
2. Add `<module>.routes.js`, `<module>.controller.js`, and `<module>.service.js`.
3. Register the router in `src/app.js` (with `requireAuth` if protected).

---

## Testing

```bash
npm test                    # Adaptive metabolic test suite
npm run test:audit          # Audit rule tests
npm run test:search         # Food search engine tests
npm run benchmark:search    # Search latency & ranking benchmarks
```

---

## Production Considerations

> **Reminder:** This codebase is no longer deployed in production. See [`gainsmap-backend`](https://github.com/purab107/gainsmap-backend) for the active production backend.

- **Security:** Rotate `BETTER_AUTH_SECRET`, restrict `FRONTEND_URL` to trusted origins, serve over HTTPS, and enforce rate limiting on public endpoints (`/api/food/search`, `/api/profile/check-email`).
- **Performance:** Use PostgreSQL connection pooling (e.g., PgBouncer or Supabase pooler) and monitor candidate counts in food search.
- **Observability:** Built-in HTTP request logging outputs method, path, status code, and response duration for every request.

---

## Troubleshooting

- **Database connection fails:** Verify PostgreSQL is running, check `DATABASE_URL` syntax, and ensure the target database exists.
- **Prisma client out of date:** Run `npm run prisma:generate` after any edit in `prisma/schema/`.
- **Unexpected search results:** Check `layer` and `category` query parameters (they act as hard filters) and profile with `npm run benchmark:search`.

---

## Contributing

1. Follow the existing module structure (`routes`, `controller`, `service`) and naming conventions.
2. Add or update tests under `test/` for any behaviour changes.
3. Run `npm test`, `npm run test:search`, and `npm run audit:food` before committing.

---

## License

ISC / Private — Historical Archive (`gramgains-backend`).
