# ❄ WINTER ARC

A full-stack 3D daily habit tracker built with Node.js, Express, SQLite, bcrypt, express-session, HTML, CSS, vanilla JavaScript, Three.js, Chart.js, and Lucide icons.

## Run

```bash
npm install
npm start
```

Open http://localhost:3000 and register a user. All habits, completions, streaks, statistics, and analytics are stored in `data/database.db` and are isolated by the authenticated session user ID.

## Features

- Secure registration, login, logout, bcrypt password hashing, and session persistence.
- Per-user habit CRUD with SQLite ownership checks on every protected endpoint.
- Daily complete/uncomplete records with a unique habit/date constraint.
- Real streak, completion, calendar, heatmap, individual analytics, overall analytics, line, donut, and bar charts.
- Premium dark winter command-center UI with responsive layouts and Three.js snow background.
