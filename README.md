
# Snooker Tracker - Deploy-ready

This version includes JWT authentication, a simple SPA frontend, and deployment configs (Docker + Render).

## Features
- Register / Login (JWT)
- Create teams & players (protected)
- Post matches (protected) — frames JSON payload
- Player handicaps updated per frame (winner -1, loser +1)
- League stats endpoints (players/teams)
- Simple SPA frontend served from /public
- Dockerfile, render.yaml, GitHub Actions workflow included

## Run locally
1. Install dependencies:
   ```bash
   npm install
   ```
2. Create admin user (register via frontend or POST /api/auth/register)
3. Start:
   ```bash
   npm start
   ```
4. Open http://localhost:4000

## Deploy to Render
1. Create a new Web Service on Render and connect your GitHub repo.
2. Add environment variable `JWT_SECRET` (required).
3. Build Command: `npm install`
4. Start Command: `npm start`
Render will provide a public URL after deployment.

## Security notes
- Change `JWT_SECRET` in production.
- Add HTTPS and stronger password policies for public usage.
- Consider PostgreSQL for persistent cloud DB (this uses SQLite for simplicity).

