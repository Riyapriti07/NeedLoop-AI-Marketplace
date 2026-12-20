# NeedLoop

**AI-Assisted Hyperlocal Resource Matching Platform.**

Instead of searching for products, users describe what they need in natural
language. NeedLoop uses semantic AI to understand the request, then finds,
ranks, and matches nearby resources by relevance, distance, availability,
and budget.

## Architecture

```text
frontend/    React + TypeScript + Tailwind (Vite)
backend/     NestJS + TypeScript + MongoDB (Mongoose)
ai-service/  Python + FastAPI + Sentence Transformers
```

```text
React → NestJS → Python FastAPI (Sentence Transformers) → structured JSON → NestJS
```

## Prerequisites

- Node.js 18+
- Python 3.10+
- MongoDB (local install, or use the included `docker-compose.yml`)
- npm

## 1. Start MongoDB

Option A — Docker:
```bash
docker compose up -d
```

Option B — local install: make sure `mongod` is running on `mongodb://localhost:27017`.

## 2. Start the AI service

```bash
cd ai-service
python3 -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
uvicorn main:app --reload --port 8000
```

First run will download the `all-MiniLM-L6-v2` sentence-transformer model
(~90MB) — this requires an internet connection the first time only.

Verify: http://localhost:8000/health and http://localhost:8000/docs

## 3. Start the backend

```bash
cd backend
npm install
cp .env.example .env
# edit .env: set MONGODB_URI, JWT_SECRET
npm run start:dev
```

Verify: http://localhost:3000/categories should return the seeded category list.

## 4. Start the frontend

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

Open http://localhost:5173

## Typical flow to test end-to-end

1. Register two accounts (e.g. "Owner" and "Seeker") — every user can act as both.
2. As Owner: **Dashboard → List a Resource** — add a Brush Cutter, category
   Agriculture, ₹400/day, allow browser location access (or it defaults to
   Salem, TN coordinates).
3. As Seeker: **Dashboard → Post a Need** — type
   *"I need something to cut grass in my field tomorrow"*, set a date,
   budget ₹500.
4. You'll be redirected to **Matching Results**, ranked by the weighted
   scoring engine (semantic 40%, distance 25%, availability 20%, budget 15%).
5. Open a resource, send a request.
6. As Owner: **Requests** → Accept — this auto-creates a Booking and blocks
   those calendar dates on the resource.
7. As either party: **Bookings** → advance status through
   accepted → confirmed → active → completed.
8. Once completed, either party can leave a **Review**.

## Troubleshooting: MongoDB Atlas connection

**Error: `querySrv ECONNREFUSED _mongodb._tcp.cluster0.xxxxx.mongodb.net`**

This means your network's DNS resolver is blocking the special "SRV" DNS
lookup that `mongodb+srv://` connection strings require (common with some
ISPs, corporate networks, or antivirus/firewall software) — it is not a
code or Atlas configuration problem.

`backend/src/main.ts` already works around this by forcing Node to use
Google/Cloudflare DNS (`8.8.8.8`, `1.1.1.1`) instead of your system's
default resolver, which fixes it in most cases with no further changes
needed on your end.

If it's still failing after that:

1. **Use the non-SRV (standard) connection string instead.** In Atlas:
   **Database → Connect → Drivers**, then look for a "standard connection
   string" / non-SRV option (or use **Connect → Compass**, which shows
   both formats). It looks like:
   ```
   mongodb://<user>:<password>@ac-xxxx-shard-00-00.xxxxx.mongodb.net:27017,ac-xxxx-shard-00-01.xxxxx.mongodb.net:27017,ac-xxxx-shard-00-02.xxxxx.mongodb.net:27017/needloop?ssl=true&replicaSet=atlas-xxxxx-shard-0&authSource=admin&retryWrites=true&w=majority
   ```
   Paste that as `MONGODB_URI` — this bypasses the SRV lookup entirely.

2. **Fall back to a local MongoDB install** (no Docker, no cloud DNS
   dependency at all):
   - Windows: install from https://www.mongodb.com/try/download/community
     (choose "Install as a Service" so it auto-starts)
   - Mac: `brew tap mongodb/brew && brew install mongodb-community && brew services start mongodb-community`
   - Linux: `sudo apt-get install -y mongodb && sudo systemctl start mongodb`

   Then set `MONGODB_URI=mongodb://localhost:27017/needloop` in
   `backend/.env` — no Atlas involvement at all.

## Notes on production readiness

- Passwords are hashed with bcrypt; auth uses JWT bearer tokens.
- Availability is enforced server-side (`bookedDates` on the resource,
  checked before request creation, booking creation, and in the matching
  engine itself) to prevent double-booking.
- Location matching uses real MongoDB `2dsphere` geospatial indexes, not
  string city names.
- Matching weights live in `backend/src/matching/matching.config.ts` so
  they're centralized rather than scattered through the codebase.
- Image upload to object storage (e.g. S3/Cloudinary) is not yet wired up —
  the `Resource.images` field currently accepts an array of URLs; swap in
  a real upload service before production use.
- Admin role: manually set `roles: ["admin"]` on a user document in MongoDB
  to access `/admin/*` endpoints (a dedicated admin-promotion flow is a
  natural next step).
