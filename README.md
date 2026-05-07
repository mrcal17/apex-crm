# Apex CRM

A multi-tenant CRM for solar / construction operations: project pipeline, lead conversion, commission tracking, permit management, and rooftop solar-panel placement against real building geometry from the Google Solar API.

Built as an independent project. ~19K LOC of TypeScript + SQL.

---

## Stack

- **Frontend:** Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS
- **Backend:** Supabase — Postgres + Auth + Realtime + Row-Level Security
- **Maps & solar:** `@vis.gl/react-google-maps` for the embedded map; Google Solar API (`buildingInsights:findClosest`) for per-roof solar potential and panel-placement geometry
- **Charts:** Recharts
- **Auth:** Supabase Auth, with custom session tracking + IP-based auto-confirm
- **Other:** lucide-react icons, drag-and-drop kanban, iCal calendar export, webhook outbound integrations

---

## What it does

### Multi-tenancy with role-based access
Four-tier role hierarchy enforced both at the application layer (`lib/roles.ts`) and the database layer (RLS):

```
superadmin > admin > manager > sales_rep
   (4)        (3)       (2)        (1)
```

- **`superadmin`** can create new organizations and assign admins
- **`admin`** owns an organization, manages users and CRM settings
- **`manager`** can approve commissions, assign work, see all team data
- **`sales_rep`** sees their own leads, projects, and commissions only

The `TAB_ACCESS` and `PERMISSIONS` maps in [`lib/roles.ts`](lib/roles.ts) gate which UI tabs each role sees and which actions they can trigger; RLS policies in [`supabase/migrations/`](supabase/migrations/) enforce the same rules on the database. The two are kept in sync so a sales rep who somehow forges a request can't read another rep's data.

### Solar-panel placement on real rooftops
The most distinctive piece. Given an address:

1. Geocode it via Google Geocoding API
2. Call Google Solar API's `buildingInsights:findClosest` to get **per-roof-segment** geometry: pitch, azimuth, area, sunshine quantiles, plane height, bounding box
3. Cache the response in Postgres with a 30-day TTL (same address won't hit the API twice)
4. Render panel polygons on the embedded Google Map, rotated by each segment's azimuth and projected from meters to lat/lng using the proper local Earth-radius conversion

The placement isn't decorative — it's the actual panel geometry the Solar API would recommend, sized to the configured panel dimensions (default 1.65m × 0.99m, 400W). Roof segments are color-coded so you can see how the system spans multiple roof faces.

See [`app/components/SolarMapOverlay.tsx`](app/components/SolarMapOverlay.tsx) for the rendering and [`app/api/solar/route.ts`](app/api/solar/route.ts) for the proxy + cache.

### Pipeline & operations
- **Lead CRUD with conversion** — leads convert to projects on win, with commission and category metadata carried over ([`lib/leadService.ts`](lib/leadService.ts))
- **Drag-and-drop kanban** for project pipeline stages
- **Action queue** + tasks per project, with stall detection (projects that haven't moved in N days surface to the top)
- **Health scores** ([`lib/healthScore.ts`](lib/healthScore.ts)) — composite metric across days-since-update, missed milestones, and pending blockers
- **Tiered commission tracking** — commission rates depend on the project category and the rep's tier
- **Permit management** with status tracking
- **Calendar export** — permits and followups exported as iCal feeds, consumable by Google Calendar / Outlook ([`app/api/calendar/route.ts`](app/api/calendar/route.ts))

### Auth and session security
- Sign-in / sign-up with join codes (org membership on signup)
- Password reset flow
- IP-based auto-confirm (`AUTO_CONFIRM_IPS` env var) for trusted office locations
- Per-session tracking in `user_sessions` — the user can see and revoke their own active sessions in Settings → Active Sessions
- Service-role-key-only API routes (e.g. session registration) bypass RLS deliberately, with auth header verification at the route entrypoint

### Other features worth noting
- Real-time Supabase subscriptions for cross-tab sync (one user updates a project, the other tab sees it without refresh)
- Lazy-loaded tabs — the dashboard renders ~1300 lines worth of UI conditionally, only mounting the active tab
- Dark / light mode with CSS-variable theming
- PDF report generation via API route
- Outbound webhooks for integrations
- Communications log (calls, emails, notes) per contact
- Mobile bottom-nav layout that swaps in below `md` breakpoint

---

## Project structure

```
apex-crm/
├── app/
│   ├── layout.tsx              # Root layout, fonts, providers
│   ├── page.tsx                # Main dashboard (~1350 lines, all tabs)
│   ├── globals.css             # Design system: CSS vars, glass cards, animations
│   ├── login/                  # Sign in / sign up / password reset
│   ├── pending-approval/       # Held users awaiting admin approval
│   ├── portal/[token]/         # Customer-facing read-only portal
│   ├── components/             # Sidebar, MobileNav, AuthProvider, charts, kanban, etc.
│   └── api/
│       ├── auth/               # Sessions, auto-confirm
│       ├── solar/              # Google Solar API proxy + Postgres cache
│       ├── calendar/           # iCal feed
│       ├── webhooks/           # Outbound webhook test
│       └── report/             # PDF generation
├── lib/
│   ├── projectService.ts       # 800+ lines, all project CRUD
│   ├── authService.ts          # Auth helpers
│   ├── leadService.ts          # Lead CRUD + conversion
│   ├── roles.ts                # RBAC: roles, TAB_ACCESS, PERMISSIONS
│   ├── healthScore.ts          # Composite project health metric
│   └── statusConfig.ts         # Centralized status labels & colors
├── supabase/migrations/        # SQL migrations (multi-tenancy, RBAC, RLS, etc.)
├── middleware.ts               # Route-level auth guards
├── schema.sql                  # Initial baseline schema
├── public/
└── package.json
```

---

## Local setup

```bash
git clone https://github.com/mrcal17/apex-crm.git
cd apex-crm
npm install
```

Create `.env.local`:

```
NEXT_PUBLIC_SUPABASE_URL=<your-supabase-project-url>
NEXT_PUBLIC_SUPABASE_ANON_KEY=<your-anon-key>
SUPABASE_SERVICE_ROLE_KEY=<your-service-role-key>
SUPABASE_ACCESS_TOKEN=<for-management-api-migrations>
GOOGLE_SOLAR_API_KEY=<google-cloud-key-with-solar-api-enabled>
NEXT_PUBLIC_GOOGLE_MAPS_KEY=<google-cloud-key-with-maps-js-api-enabled>
AUTO_CONFIRM_IPS=
```

Apply migrations from `supabase/migrations/` to your Supabase project (via the dashboard SQL editor or the Management API). Then:

```bash
npm run dev
```

Server runs at `http://localhost:8080`.

---

## Status

Independent project. Code is the artifact — the deployed instance runs from a private branch tied to a specific Supabase tenant and isn't a public demo.

The history in this public repo is squashed to a single initial commit — earlier iteration history lives elsewhere.
