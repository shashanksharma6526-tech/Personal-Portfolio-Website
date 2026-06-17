# Portfolio — Plain HTML/CSS/JS + Node/Express + MongoDB

A personal portfolio site with a real backend behind it. The frontend fetches
its projects and skills from a live Express API backed by MongoDB, and the
contact form writes submissions straight into the database. A small "API
online" indicator in the nav pings the backend on load, so the integration
is visible, not just functional.

The design is built around the idea of a technical drawing set: the page is
"Sheet 00," each section is numbered like the next sheet in the set (01
About, 02 Skills, 03 Projects, 04 Contact), and the hero includes a literal
title block (the metadata box printed on every blueprint).

## Stack

- **Frontend:** plain HTML, CSS, and vanilla JavaScript (no framework, no
  build step)
- **Backend:** Node.js + Express
- **Database:** MongoDB (via Mongoose)

## Folder structure

```
portfolio/
├── backend/
│   ├── config/db.js        MongoDB connection
│   ├── models/              Project, Skill, Message schemas
│   ├── routes/               /api/projects, /api/skills, /api/contact
│   ├── seed.js               populates the DB with example content
│   ├── server.js             Express app entry point
│   ├── .env.example
│   └── package.json
└── frontend/
    ├── index.html
    ├── css/style.css
    └── js/main.js
```

## 1. Prerequisites

- Node.js 18+ and npm
- A MongoDB database, either:
  - **Local:** install MongoDB Community Server and have `mongod` running, or
  - **Cloud:** a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster
    (gives you a connection string like
    `mongodb+srv://user:pass@cluster.mongodb.net/portfolio`)

## 2. Set up the backend

```bash
cd backend
npm install
cp .env.example .env
```

Open `.env` and set `MONGODB_URI` to your local or Atlas connection string.

Load the database with example content:

```bash
npm run seed
```

This adds 4 example projects and 15 example skills so the site isn't empty
the first time you run it. Re-run it any time after editing the arrays in
`seed.js` to reset the data.

Start the server:

```bash
npm run dev      # restarts automatically on file changes (nodemon)
# or
npm start        # plain node
```

Visit **http://localhost:5000** — Express serves the frontend and the API
from the same port, so there's nothing else to start.

## 3. How the pieces talk to each other

- `GET /api/health` — the nav's status dot pings this on page load. Green
  means the API responded; the frontend then fetches real data. If it fails,
  the dot turns red and the page falls back to a small built-in preview
  data set (in `frontend/js/main.js`) so the layout still looks right.
- `GET /api/projects`, `GET /api/skills` — populate the Projects and Skills
  sections.
- `POST /api/contact` — the contact form submits here and the message is
  saved to MongoDB (check it with `mongosh` or MongoDB Compass, or build an
  admin view later if you want one).
- `POST` / `PUT` / `DELETE` on `/api/projects` and `POST` on `/api/skills`
  exist for managing content directly (e.g. with Postman) without having to
  re-run the seed script every time.

## 4. Make it yours

This ships with placeholder content for a fictional "Maya Chen" so the
layout has something real to display. Before publishing:

- **Personal info:** update the name, bio, facts, and contact links directly
  in `frontend/index.html` (hero, About, and Contact sections), and the
  `emailValue` / GitHub / LinkedIn placeholders in the Contact section.
- **Projects & skills:** edit the arrays in `backend/seed.js`, then run
  `npm run seed` again. Also update `FALLBACK_PROJECTS` /
  `FALLBACK_SKILLS` in `frontend/js/main.js` to match, so the offline
  preview stays consistent with your real data.
- **Title block:** the hero's "Drawn by / Role / Status" box is in
  `index.html` under `.titleblock`.

## 5. Deploying

**Option A — single service (simplest):** deploy the `backend/` folder to a
host that runs Node (Render, Railway, Heroku, etc.). Since Express already
serves the frontend as static files, one deployed service handles both.
Set the `MONGODB_URI` environment variable on the host to your Atlas
connection string (a cloud database is required here — your laptop's local
MongoDB won't be reachable from the host).

**Option B — split deploy:** host the `frontend/` folder on a static host
(Netlify, Vercel, GitHub Pages) and the `backend/` folder separately
(Render, Railway). If you do this:

1. In `frontend/js/main.js`, set `API_BASE` to your deployed backend's full
   URL, e.g. `'https://your-api.onrender.com'`.
2. The backend already has `cors()` enabled so it accepts requests from a
   different origin; for production you may want to restrict it to your
   frontend's exact domain instead of allowing all origins (see the
   [cors package docs](https://www.npmjs.com/package/cors)).

## Notes

- `backend/.env` is git-ignored — never commit real database credentials.
- The contact form only stores messages in MongoDB; it doesn't send email
  notifications. If you want that, look at adding
  [Nodemailer](https://nodemailer.com/) inside `backend/routes/contact.js`.
- This was built and syntax-checked in a sandboxed environment without
  network access, so `npm install` and an actual MongoDB connection haven't
  been run end-to-end yet. Test it locally with the steps above before you
  rely on it or deploy it.
