# 🚆 RailCTL — Indian Railways Admin Dashboard

A full-stack Next.js dashboard for tracking Indian Railways data in real time.

## Features
- **Live Train Status** — Real-time tracking with station progress
- **PNR Lookup** — Passenger booking & seat details
- **Train Schedule** — Complete route timetable for any train
- **Trains Between Stations** — Find all trains on a route by date

## Setup

### 1. Install dependencies
```bash
npm install
```

### 2. Configure API key
Create `.env.local` and add your RapidAPI key:
```
RAPIDAPI_KEY=your_rapidapi_key_here
```

### 3. Subscribe to the API on RapidAPI
- Go to [rapidapi.com](https://rapidapi.com)
- Search for **"IRCTC"** or **"Indian Railway"**
- Subscribe to `irctc1.p.rapidapi.com` (free tier available)
- Copy your `x-rapidapi-key`

### 4. Run the app
```bash
npm run dev
```

Visit `http://localhost:3000`

## Tech Stack
- **Next.js 14** (App Router)
- **RapidAPI** — `irctc1.p.rapidapi.com`
- Custom CSS with CSS variables (no Tailwind, no UI libs)
- Server-side API routes (key never exposed to client)

## API Routes
| Route | Purpose |
|---|---|
| `GET /api/live-status?trainNo=12301&date=0` | Live train tracking |
| `GET /api/pnr?pnr=2145678901` | PNR status |
| `GET /api/station-schedule?stationCode=12301` | Train route timetable |
| `GET /api/trains-between?from=NDLS&to=BCT&date=18-03-2026` | Trains between stations |
