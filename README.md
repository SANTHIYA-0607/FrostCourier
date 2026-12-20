<p align="center"> <img src="docs/assets/hero-snow.svg" alt="FrostCourier (Blanket Run) — Winter Hacks 2026" width="100%" /> </p>

# FrostCourier (Blanket Run)

A winter-relief coordination platform connecting **blanket donors**, **field volunteers**, **verified shelters/NGOs**, and **platform admins** — from donation listing and document-gated onboarding to route-aware pickups, live WebSocket tracking, and confirmed shelter handoff.

Built in four days (Dec 17–20, 2026) for **Event 03 · Bharat Builds Tour — Winter Hacks** (WeMakeDevs × AWS Builder Center) by **Team Cold Crew** (`Q7TNVX`).

**One UI, three API adapters, dual persistence.** The React/TypeScript frontend talks to a single typed contract (`src/api/types.ts`) and switches between an in-browser demo seed (`demo.ts`), a custom Express + WebSocket + DynamoDB backend (`express.ts`), and an AWS Amplify Gen 2 serverless backend (`live.ts`). Every critical transition — account approval, bundle claiming, stock reconciliation, delivery tracking, and shelter confirmation — is enforced server-side with dedicated validators and automated tests, never trusted to the client.

```text
  Public Home · Auth · Donor · Volunteer · Shelter · Admin   (React + Vite + TS)
                 blanket-run-frontend/frontend/src/
                                 │
                    API Adapter (src/api/index.ts)
          ┌──────────────────────┼──────────────────────┐
          ▼                      ▼                      ▼
       demo.ts              express.ts               live.ts
   (local seed.ts)     (REST + WebSockets)      (Amplify Gen 2)
                                 │                      │
                                 ▼                      ▼
                  ┌──────────────────────────┐  ┌──────────────────────────┐
                  │  CUSTOM BACKEND          │  │  AWS AMPLIFY GEN 2       │
                  │  backend/src/            │  │  frontend/amplify/       │
                  │                          │  │                          │
                  │ • Express REST API       │  │ • Cognito Auth +         │
                  │   (6 route groups)       │  │   post-confirmation λ    │
                  │ • Auth + RBAC Middleware │  │ • Amplify Data (AppSync) │
                  │ • Input Validators       │  │ • impact-summary λ       │
                  │ • Domain Services +      │  │ • Amplify Storage (S3)   │
                  │   deliveryManagement     │  └────────────┬─────────────┘
                  │ • liveTrackingWs.js (WS) │               │
                  │ • routeService.js        │               │
                  │ • documentStorage.js     │               │
                  └────────────┬─────────────┘               │
                               │                             │
                  ┌────────────┴────────────┐                │
                  ▼                         ▼                ▼
         Repository Layer            Private Docs     AWS Managed Services
     ┌──────────┴──────────┐        (verification     • Amazon DynamoDB
     ▼                     ▼          PDFs/PNGs)      • Amazon S3
Standard Repos      DynamoDB Adapters                 • Amazon Cognito
(*.repository.js)   (dynamodb/*.js)                   • AWS Lambda
                           │
                           ▼
               Amazon DynamoDB / Local
```

> **A note on names.** The product is **FrostCourier**. The frontend directory is `blanket-run-frontend/frontend/` because the project grew directly out of the Winter Hacks **Blanket Run** track. We kept the directory name intact in the repo and in this README so every path and deployment command matches the actual tree.

<p align="center"> <img src="docs/assets/snow-divider.svg" alt="" width="100%" /> </p>

## Why This Exists (The Hard Part of Blanket Run)

The Winter Hacks brief for **Blanket Run** named the exact failure mode that breaks informal winter drives:

> *"Help a volunteer group turn a pile of donated blankets and jackets into useful deliveries. Show what each collection point has, what nearby shelters have asked for, and which pickups volunteers have claimed. **The hard part: keeping stock accurate when two volunteers claim the same bundle or a shelter's needs change mid-route.**"*

Spreadsheets and group chats break on three things during a cold wave:

1. **Unverified actors.** Anyone can claim to be a shelter or a pickup driver. FrostCourier routes both shelters and volunteers through a **verification document upload + admin approval gate** (`documentStorage.js`, `UsersApprovals.tsx`, `ProofViewer.tsx`) before they can claim or receive blankets.
2. **Double-claimed bundles & drifting stock.** Two volunteers driving to the same pickup wastes time while another shelter runs dry. Donation matching, pickup claims, volunteer inventory stock, and shelter receipts share one backend lifecycle (`deliveryManagement.service.js`, `donor.service.js`, `volunteer.service.js`, `shelter.service.js`) backed by DynamoDB repository adapters.
3. **Blind mid-route deliveries.** Once blankets leave a donor's door, nobody knows where they are until someone knocks. FrostCourier pairs route calculation (`routeService.js`) with a WebSocket live-tracking server (`liveTrackingWs.js` + `DeliveryTrackingSheet.tsx` + `Map.tsx`) so active deliveries stay visible through confirmed handoff.

---

## Status

| Stage | What | Implementation | State |
| :--- | :--- | :--- | :--- |
| **1** | Auth, JWT tokens, RBAC & role-gated registration | `auth.*`, `auth.middleware.js`, `role.middleware.js`, `generateToken.js` | ✅ |
| **2** | Verification document storage & admin approval queue | `documentStorage.js`, `admin.*`, `UsersApprovals.tsx`, `ProofViewer.tsx` | ✅ |
| **3** | Donor listings, saved map addresses, NGO search & matching | `donor.*`, `MyDonations.tsx`, `FindNgo.tsx`, `Matches.tsx`, `Addresses.tsx` | ✅ |
| **4** | Shelter needs editor & incoming delivery confirmation | `shelter.*`, `ShelterNeeds.tsx`, `NeedEditor.tsx`, `Incoming.tsx` | ✅ |
| **5** | Volunteer pickups, inventory stock & route service | `volunteer.*`, `deliveryManagement.service.js`, `routeService.js`, `VolunteerPickups.tsx`, `VolunteerStock.tsx` | ✅ |
| **6** | Live WebSocket delivery tracking & map overlay | `liveTrackingWs.js`, `DeliveryTrackingSheet.tsx`, `Map.tsx` | ✅ |
| **7** | DynamoDB schema, repository adapters & local runtime | `config/dynamodb.js`, `repositories/dynamodb/*.dynamodb.repository.js`, `docs/dynamodb/final-schema.md` | ✅ |
| **8** | AWS Amplify Gen 2 backend definitions & hosting config | `amplify/auth/`, `amplify/data/`, `amplify/storage/`, `amplify/functions/impact-summary/`, `amplify.yml` | ⚠️ live deploy pending |

Stage 8 is marked `⚠️` deliberately. The Amplify Gen 2 backend resources (`backend.ts`, Auth + `post-confirmation` Lambda, Data, Storage, and `impact-summary` Lambda) and `amplify.yml` are written in the repo, and final cloud deployment + demo recording are the last steps before submission.

**Verification:** **86/86 backend tests passing** across 26 test files under `backend/tests/`, with frontend TypeScript type-checking and production builds passing cleanly.

<p align="center"> <img src="docs/assets/snow-divider.svg" alt="" width="100%" /> </p>

## Built on AWS (Event 03 · Winter Hacks)

Every AWS service listed here maps directly to code in this repository:

| AWS Service | Where It Lives in the Repo | Role in FrostCourier |
| :--- | :--- | :--- |
| **AWS Amplify Hosting** | `blanket-run-frontend/frontend/amplify.yml` | Builds and serves the Vite + React TypeScript SPA from the monorepo path `blanket-run-frontend/frontend`. |
| **AWS Amplify Gen 2** | `blanket-run-frontend/frontend/amplify/backend.ts` | TypeScript infrastructure-as-code defining Auth, Data, Storage, and Lambda resources. |
| **Amazon DynamoDB** | `backend/src/config/dynamodb.js`, `backend/src/repositories/dynamodb/*.dynamodb.repository.js`, `docs/dynamodb/final-schema.md` | Persistent data layer for users, shelters, needs, donations, matches, volunteer pickups, and stock — verified with dedicated adapter tests and DynamoDB Local runtime suites. |
| **Amazon Cognito + Lambda Trigger** | `blanket-run-frontend/frontend/amplify/auth/resource.ts`, `post-confirmation/handler.ts` | User authentication and post-confirmation signup trigger. |
| **AWS Lambda** | `blanket-run-frontend/frontend/amplify/functions/impact-summary/handler.ts` | Serverless function generating platform impact summaries. |
| **Amazon S3 (Amplify Storage)** | `blanket-run-frontend/frontend/amplify/storage/resource.ts` | Managed cloud object storage for private documents and verification assets. |
| **AWS AppSync / Amplify Data** | `blanket-run-frontend/frontend/amplify/data/resource.ts` | Managed data schema backing the `live.ts` frontend adapter. |

---

## End-to-End Application Workflow

```text
[1] Public Home & Signup (Donor / Volunteer / Shelter)
        │  Volunteers & Shelters upload verification PDF/PNG
        ▼
[2] Admin Verification Queue (UsersApprovals.tsx + ProofViewer.tsx)
        │  Admin reviews uploaded proof document → approves account
        ▼
[3] Shelter Publishes Needs (ShelterNeeds.tsx + NeedEditor.tsx)
        │  Active blanket requirements & priority needs go live
        ▼
[4] Donor Lists Blankets & Matches (MyDonations.tsx + FindNgo.tsx + Map.tsx)
        │  Saved pickup address + donation matched against open shelter needs
        ▼
[5] Volunteer Claims Pickup & Streams Location (VolunteerPickups.tsx + VolunteerStock.tsx)
        │  routeService.js calculates route · liveTrackingWs.js pushes live updates
        ▼
[6] Shelter Confirms Incoming Receipt (Incoming.tsx + deliveryManagement.service.js)
           Stock reconciles, donor notified (DonorNotificationsBell.tsx), delivery closes
```

### Portals Built in the UI

* **Public & Auth:** `Home.tsx`, `Auth.tsx`, `Profile.tsx`
* **Donor:** `DonorDashboard.tsx`, `MyDonations.tsx`, `FindNgo.tsx`, `Matches.tsx`
* **Volunteer:** `VolunteerPickups.tsx`, `VolunteerStock.tsx`, `VolunteerShelters.tsx`
* **Shelter:** `ShelterNeeds.tsx`, `Incoming.tsx`
* **Admin:** `AdminDashboard.tsx`, `UsersApprovals.tsx`, `AdminDonations.tsx`, `AdminNeeds.tsx`, `AdminPickups.tsx`

<p align="center"> <img src="docs/assets/snow-divider.svg" alt="" width="100%" /> </p>

## Architecture Notes & Trade-offs

Things worth knowing before reading the code or deploying it:

### 1. Three frontend API adapters behind one contract

`blanket-run-frontend/frontend/src/api/index.ts` routes every UI request through a shared type contract (`src/api/types.ts`) to one of three adapters:

* **`demo.ts`** — self-contained browser demo backed by `seed.ts` (zero backend required; paired with `DemoPanel.tsx`).
* **`express.ts`** (61.9 KB) — full integration with the custom Node.js Express REST API and WebSocket live-tracking server (`backend/`).
* **`live.ts`** (24.0 KB) — direct integration with AWS Amplify Gen 2 resources (`amplify/`).

Because views only import from `src/api/index.ts`, switching modes never requires editing portal components.

### 2. Dual repositories keep DynamoDB testable offline

`backend/src/repositories/` keeps standard repositories (`user`, `shelter`, `donation`, `volunteer`) alongside DynamoDB adapters (`repositories/dynamodb/*.dynamodb.repository.js`, `itemHelpers.js`, `seedReference.js`). Every adapter is tested independently and against DynamoDB Local (`dynamodbLocalIntegration.test.js`, `dynamodbLocalRuntime.test.js`), following `docs/dynamodb/final-schema.md`.

### 3. Stateful WebSockets vs. Serverless Amplify Hosting

AWS Amplify Hosting serves the React SPA (`blanket-run-frontend/frontend/`) and provisions the serverless `amplify/` Gen 2 stack. When running with the `express.ts` adapter, `backend/src/server.js` holds persistent WebSocket connections (`liveTrackingWs.js`) for live volunteer coordinate updates — which requires a long-running AWS compute host (App Runner, ECS Fargate, or EC2) connected to the Amplify frontend via environment variables.

### 4. Local verification proofs vs. S3 in production

During local development and automated test runs, `documentStorage.js` writes uploaded verification PDFs/PNGs into `backend/.data/private-documents/verification-docs/`. Those local test files stay out of production git commits; in cloud deployment, verification documents belong in Amazon S3 (`amplify/storage/resource.ts` or S3-backed storage) so container restarts never wipe pending proofs.

<p align="center"> <img src="docs/assets/snow-divider.svg" alt="" width="100%" /> </p>

## Bugs Worth Remembering (Found and Fixed)

Eight real issues Cold Crew hit and resolved during the 4-day sprint — mostly surfaced when wiring the React portals directly against the live Express + DynamoDB backend:

1. **Role-based authorization leaks across portals.** Endpoints across Donor, Volunteer, Shelter, and Admin modules had access-control gaps when users switched roles or hit cross-role routes. Tightened route-level guards across `auth.middleware.js` and `role.middleware.js` so every role is strictly isolated server-side.

2. **Loose registration validation & duplicate accounts.** Malformed phone numbers and repeated registration attempts slipped through early signup flows. Hardened `auth.validator.js` and registration services with explicit phone-number format checks and duplicate-account rejection.

3. **Frontend–backend endpoint & response-shape mismatches.** Integrating `src/api/express.ts` against the Express controllers exposed mismatched route paths and response-envelope parsing errors. Aligned the frontend adapter with `apiResponse.js` and the actual backend route contracts.

4. **Duplicate notifications & volatile read status.** Notification events could fire more than once for the same transition, and read states did not persist reliably across reloads. Implemented deduplicated notification generation, duplicate-event prevention, and persistent read-status tracking (`DonorNotificationsBell.tsx` + backend services).

5. **Unsafe mid-route order cancellation & quantity edits.** Donors/orders could be cancelled or have blanket quantities modified after a delivery had already crossed the halfway stage, breaking volunteer stock counts. Locked down cancellation and quantity-modification workflows in `deliveryManagement.service.js` and `donor.service.js` with halfway-stage restrictions.

6. **Frontend runtime crashes & local server connectivity.** Unhandled edge states in the UI triggered runtime crashes, and local frontend-to-backend requests failed on connectivity/origin mismatches. Fixed the runtime guards and stabilized local dev server connectivity.

7. **Database state retention across restarts.** Verified that DynamoDB-backed records survive full backend server restarts without losing active users, donations, or delivery state (`dynamodbLocalRuntime.test.js`).

8. **Test suite & production build stability.** Brought the full verification gate to green: **86/86 backend tests passing**, clean TypeScript type-checking, and passing Vite production builds.

<p align="center"> <img src="docs/assets/snow-divider.svg" alt="" width="100%" /> </p>

## Bring-Up (Local Development on Windows / Linux / macOS)

Requires **Node.js 18+** (and **DynamoDB Local** if running the DynamoDB local runtime suites).

### 1. Backend (`backend/`)

```bash
cd backend
npm install
```

Create `backend/.env` using the keys expected by `backend/src/config/env.js`:

```env
# Fill from backend/src/config/env.js before running locally
```

Start the server or run the test suite:

```bash
npm start            # or npm run dev (per backend/package.json)
npm test             # runs all 86 backend tests across 26 test files
```

### 2. Frontend (`blanket-run-frontend/frontend/`)

```bash
cd blanket-run-frontend/frontend
npm install
```

Copy the environment template:

```powershell
# Windows PowerShell
Copy-Item .env.example .env
```

```bash
# Git Bash / macOS / Linux
cp .env.example .env
```

Start the Vite dev server or verify the production build:

```bash
npm run dev
npm run build        # TypeScript type-check + production bundle
```

Update `.env` (from `blanket-run-frontend/frontend/.env.example`) to select the active API adapter (`demo`, `express`, or `live`) and point to your backend URL.

---

## Deploying to AWS Amplify (Monorepo Setup)

Because the frontend and Amplify Gen 2 backend live in a nested directory, configure Amplify Hosting as a monorepo:

1. Push the repository to GitHub (keep `.env` files and local test artifacts in `backend/.data/` git-ignored).
2. Open the **AWS Amplify Console** → **Create new app** → select **GitHub** and choose your repository and branch.
3. Check **My app is a monorepo** and set the app root directory to:

   ```text
   blanket-run-frontend/frontend
   ```

   *(Amplify automatically sets `AMPLIFY_MONOREPO_APP_ROOT=blanket-run-frontend/frontend` and matches `appRoot` in `amplify.yml`.)*
4. Under **Hosting → Environment variables**, add the variables required by `blanket-run-frontend/frontend/.env.example` (including the live HTTPS/WSS backend URL if deploying in `express` mode).
5. Review the service role and build settings, then choose **Save and deploy**.

### Submission Links

* **Live AWS Amplify URL:** *Deployment pending — will be updated once live*
* **Demo Video (< 3 min):** *Recording pending — will be updated once uploaded*

<p align="center"> <img src="docs/assets/snow-divider.svg" alt="" width="100%" /> </p>

## Repository Layout

```text
.
├── backend/
│   ├── src/
│   │   ├── app.js                         # Express app wiring & middleware stack
│   │   ├── server.js                      # HTTP + WebSocket server entrypoint
│   │   ├── config/
│   │   │   ├── env.js                     # Environment configuration loader
│   │   │   └── dynamodb.js                # AWS DynamoDB / Local client config
│   │   ├── routes/                        # public · auth · donor · volunteer · shelter · admin
│   │   ├── controllers/                   # Request/response handlers per role
│   │   ├── services/                      # Domain logic + deliveryManagement.service.js
│   │   ├── validators/                    # Schema & payload validation per role
│   │   ├── middleware/                    # auth.middleware · role.middleware · error.middleware
│   │   ├── repositories/
│   │   │   ├── *.repository.js            # Standard repositories (user, shelter, donation, volunteer)
│   │   │   └── dynamodb/                  # DynamoDB adapters + itemHelpers + seedReference
│   │   └── utils/
│   │       ├── apiResponse.js             # Standardized API response envelope
│   │       ├── documentStorage.js         # Verification document storage (PDF/PNG)
│   │       ├── generateToken.js           # Auth token generator
│   │       ├── liveTrackingWs.js          # WebSocket live delivery tracking server
│   │       └── routeService.js            # Pickup-to-shelter route calculations
│   ├── tests/                             # 26 test suites (86/86 passing: unit, WS, DynamoDB Local, E2E)
│   ├── package.json
│   └── README.md
│
├── blanket-run-frontend/
│   └── frontend/
│       ├── amplify/                       # AWS Amplify Gen 2 backend (IaC)
│       │   ├── backend.ts                 # Root Amplify backend definition
│       │   ├── auth/                      # Cognito Auth + post-confirmation Lambda trigger
│       │   ├── data/                      # Amplify Data schema (resource.ts)
│       │   ├── storage/                   # Amplify S3 Storage (resource.ts)
│       │   └── functions/impact-summary/  # Impact summary Lambda function
│       ├── src/
│       │   ├── api/                       # index.ts switcher · demo.ts · express.ts · live.ts · types.ts · seed.ts
│       │   ├── auth/session.tsx           # Client session provider
│       │   ├── components/                # Map · DeliveryTrackingSheet · ProofViewer · NeedEditor · Addresses · UI
│       │   ├── lib/                       # router · theme · format · useData · views
│       │   ├── pages/                     # public · auth · donor · volunteer · shelter · admin · Profile
│       │   └── styles/                    # app.css · portal.css
│       ├── amplify.yml                    # Amplify Hosting build specification
│       ├── .env.example
│       ├── vite.config.ts
│       └── package.json
│
├── docs/
│   ├── assets/                            # Animated dark-mode snowfall SVGs for README
│   └── dynamodb/
│       ├── final-schema.md                # Full DynamoDB table, key & GSI specification
│       └── stage-3-implementation-plan.md # DynamoDB migration & implementation plan
│
└── frontend-backend-integration-plan.md   # Frontend ↔ Backend contract & integration plan
```

---

## Test Suite (`backend/tests/` — 86/86 Passing Across 26 Files)

| Area | Test Files |
| :--- | :--- |
| **Auth, Roles & Profiles** | `auth.test.js`, `stage5Registration.test.js`, `profileSettings.test.js` |
| **Donor & Matching** | `donor.test.js`, `myDonations.test.js`, `matchesAndPickups.test.js`, `matchingPickup.test.js` |
| **Volunteer & Live Tracking** | `volunteer.test.js`, `volunteerTracking.test.js`, `volunteerE2E.test.js`, `liveTrackingWs.test.js`, `routeService.test.js` |
| **Shelter & Delivery Lifecycle** | `shelter.test.js`, `shelters.test.js`, `deliveryManagement.test.js` |
| **Admin, Dashboard & Public** | `admin.test.js`, `dashboard.test.js`, `public.test.js` |
| **DynamoDB Adapters & Local Runtime** | `userDynamoDbAdapter.test.js`, `shelterDynamoDbAdapter.test.js`, `donationDynamoDbAdapter.test.js`, `volunteerDynamoDbAdapter.test.js`, `dynamodbLocalIntegration.test.js`, `dynamodbLocalRuntime.test.js` |
| **System & Health** | `e2e.test.js`, `health.test.js` |

---

## Non-Negotiable Rules

1. **No unverified operational actors.** Shelters and volunteers cannot claim pickups or receive blankets until their verification documents pass admin approval.
2. **Server-side authorization and validation on every route.** `auth.middleware.js`, `role.middleware.js`, and `validators/*.validator.js` enforce permissions and payload shapes independently of the UI.
3. **Single data contract across backends.** Standard repositories and DynamoDB adapters follow `docs/dynamodb/final-schema.md`; all three frontend adapters (`demo`, `express`, `live`) follow `src/api/types.ts`.
4. **No test artifacts or secrets in production deploys.** `.env` credentials and local test uploads under `backend/.data/` stay out of version control.

<p align="center"> <img src="docs/assets/snow-divider.svg" alt="" width="100%" /> </p>

## Event & Team — Cold Crew

Built for **Event 03 · Bharat Builds Tour — Winter Hacks** (Dec 17–20, 2026), hosted by **WeMakeDevs** in collaboration with **AWS Builder Center**.

* **Track / Prompt:** Blanket Run (Winter & Festive Season on AWS)
* **Team Name:** Cold Crew
* **Team Code:** `Q7TNVX`

### Contributors

| Member | Handle | Role | Focus |
| :--- | :--- | :--- | :--- |
| **SANTHIYA E 25CS664** | `@santhiyae25cs664` | **Team Leader** | DynamoDB |
| **Benjamin Franklin A** | `@lol_sico_9t5` | **Contributor** | Frontend, AWS Amplify, UI |
| **Pragathy Maheswaran** | `@pragathy` | **Contributor** | Backend, Testing |
| **Akil Mithran** | `@akilmithran` | **Contributor** | Testing, Docs, Verification Flow |

<p align="center"> <img src="docs/assets/footer-snow.svg" alt="Team Cold Crew — Winter Hacks 2026" width="100%" /> </p>
