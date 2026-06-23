# Echoes of Oblivion — Complete Project Documentation

> A browser-based multiplayer arena game built with **Express**, **Socket.IO**, **Three.js**, **MongoDB/Mongoose**, **Redis**, session+JWT authentication, Multer image uploads, and SendGrid email — plus an admin panel protected by an email-OTP second factor.

This document is written so that someone with **no prior knowledge of this codebase** can install it, run it, understand every file, and rebuild it from scratch. It reflects the **actual current state of the code on disk**, not just the intended design — including dead code, duplicate experimental files, and known bugs, all called out explicitly.

---

## ⚠️ SECURITY WARNING — READ THIS FIRST

This repository currently has **real, live secrets committed to git**:

- `.env` is tracked by git (`git ls-files` confirms it) and contains a **real MongoDB Atlas username/password**, a **real SendGrid API key**, a JWT signing secret, and an admin password.
- `atlas-credentials.env` (untracked, but present on disk) duplicates the MongoDB credentials in plaintext.

**Before doing anything else:**

1. **Rotate every credential** in `.env` right now — MongoDB Atlas DB user password, SendGrid API key, `JWT_SECRET`, `SESSION_SECRET`, `ADMIN_PASSWORD`. Assume they are already public if this repo has ever been pushed to a public GitHub remote.
2. Untrack the file: `git rm --cached .env` (keep the local copy, just stop git from tracking it — `.gitignore` already lists `.env`, it was just added to git *before* the ignore rule existed).
3. If the repo is public, the secrets remain in git history even after removal — consider `git filter-repo` / BFG Repo-Cleaner, or simply treat the credentials as burned and rotate them (rotation is sufficient; history-scrubbing is optional hardening).
4. Delete or `.gitignore` `atlas-credentials.env` — it should never have been created with real values in a place a docs tool (or a teammate) could read it.

All credential values shown anywhere below in this document are **placeholders**. Do not reuse the ones currently sitting in your `.env` file once you've rotated them.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Tech Stack](#2-tech-stack)
3. [Prerequisites](#3-prerequisites)
4. [Full Project Structure](#4-full-project-structure)
5. [Quick Start (Run the existing project)](#5-quick-start-run-the-existing-project)
6. [Environment Variables Reference](#6-environment-variables-reference)
7. [npm Dependencies — what's actually used](#7-npm-dependencies--whats-actually-used)
8. [Database Layer (MongoDB / Mongoose)](#8-database-layer-mongodb--mongoose)
9. [Server Entry Point — `server.js`](#9-server-entry-point--serverjs)
10. [Routing Map (every route in the app)](#10-routing-map-every-route-in-the-app)
11. [Authentication System Deep Dive](#11-authentication-system-deep-dive)
12. [User Controller Deep Dive](#12-user-controller-deep-dive)
13. [Admin Panel + Redis OTP Flow Deep Dive](#13-admin-panel--redis-otp-flow-deep-dive)
14. [Real-Time Multiplayer — Socket.IO + the `World` Tick Loop](#14-real-time-multiplayer--socketio--the-world-tick-loop)
15. [Game Frontend — Three.js Scene (`public/players.js`)](#15-game-frontend--threejs-scene-publicplayersjs)
16. [Views (EJS Templates) Reference](#16-views-ejs-templates-reference)
17. [File Uploads — Multer](#17-file-uploads--multer)
18. [Email — Nodemailer + SendGrid](#18-email--nodemailer--sendgrid)
19. [Legacy / Experimental Files (not used by `npm start`)](#19-legacy--experimental-files-not-used-by-npm-start)
20. [Docker / docker.yaml](#20-docker--dockeryaml)
21. [Known Bugs, Quirks & Gotchas](#21-known-bugs-quirks--gotchas)
22. [Rebuilding This Project From Scratch (step-by-step)](#22-rebuilding-this-project-from-scratch-step-by-step)
23. [Troubleshooting](#23-troubleshooting)

---

## 1. Project Overview

**Echoes of Oblivion** is a full-stack Node.js web app:

- Visitors land on `/` — a marketing-style page with a feedback form.
- They **sign up** (with a required profile photo upload) and **sign in**.
- After login they reach a **dashboard** (`/user`) that lets them go to their **profile** or into the **game**.
- The game (`/mainScene`) is a **server-authoritative 3D arena** rendered with Three.js: up to 2 players per "room", boxes that move/collide/take damage, live chat, and typing indicators — all synced over Socket.IO.
- There's a separate, **email-OTP-gated admin area** (`/admin/...`) that uses **Redis** to store one-time passcodes and lets an admin view collected feedback.

The codebase also contains several **older/experimental versions** of the server and the game client (different physics models, different 3D rendering styles) that are **not wired into the running app** — they're explained in [Section 19](#19-legacy--experimental-files-not-used-by-npm-start) so you don't waste time trying to run them.

---

## 2. Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Runtime | Node.js + Express 5 | HTTP server & routing |
| Real-time | Socket.IO 4 | Bidirectional player/chat sync over WebSocket |
| 3D rendering | Three.js r128 (loaded from CDN) | Game scene, meshes, camera |
| Label overlays | Three.js `CSS2DRenderer` (CDN) | Player name/HP tags floating in 3D space |
| Database | MongoDB + Mongoose 9 | User accounts, feedback storage |
| Cache / ephemeral store | Redis (via `ioredis`) | One-time-passcode storage for the admin login flow |
| Sessions | `express-session` + `connect-flash` | Server-side login state + one-time flash messages |
| Tokens | `jsonwebtoken` (JWT) | Stateless auth cookie issued at login |
| Password hashing | `bcryptjs` | Salts & hashes user passwords |
| File uploads | `multer` | Profile picture uploads (disk storage) |
| Email | `nodemailer` via SendGrid SMTP | Signup welcome email + admin OTP email |
| Templating | EJS | Server-rendered HTML views |
| Dev tooling | `nodemon` | Auto-restarts the server on file changes |

---

## 3. Prerequisites

Install these before you start:

- **Node.js** v18+ and **npm** (bundled with Node)
- **MongoDB** — either a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster, or a local MongoDB instance (Docker Compose file included, see [Section 20](#20-docker--dockeryaml))
- **Redis** — required for the admin OTP flow (`ioredis` connects to `redis://localhost:6379` by default if `REDIS_URL` isn't set). Easiest: `docker.yaml` spins one up.
- **A SendGrid account** (or any SMTP-compatible provider) if you want signup/OTP emails to actually send. Without it, signup/admin-login will still work but the `transporter.sendMail()` calls will throw/log errors.
- **Docker Desktop** (optional, only needed if you want to use `docker.yaml` for Mongo + Redis instead of installing them natively)

---

## 4. Full Project Structure

```
Echoes of Oblivion/
├── server.js                  ← ★ CANONICAL entry point (npm start runs this)
├── alphaserver.js              ← legacy/experimental server (NOT run by npm start)
├── serversafe.js                ← legacy/experimental server (NOT run by npm start)
├── package.json                ← deps + "start": "nodemon server.js"
├── package-lock.json
├── .env                         ← ⚠️ secrets — see security warning above
├── atlas-credentials.env        ← ⚠️ duplicate Mongo creds — see security warning
├── docker.yaml                  ← docker-compose for local Mongo + Redis (no app container)
├── Dockerfile                   ← currently EMPTY (0 bytes) — app is not containerized yet
│
├── controllers/
│   ├── auth.js                 ← signup/signin/logout/JWT/session middleware/edit-profile
│   ├── user.js                 ← dashboard, profile, landing page, feedback form handler
│   └── admin.js                ← admin login, Redis OTP issue/verify, feedback dashboard
│
├── routes/
│   ├── auth.js                 ← /signup /signin /mainScene /editProfile /error
│   ├── user.js                 ← /user /profile / (landing + feedback POST)
│   └── admin.js                ← /admin/verify/otp /verifyotp /admin/dashboard
│
├── models/
│   ├── user.js                 ← Mongoose `user` schema/model
│   └── feedback.js             ← Mongoose `feedback` schema/model
│
├── util/
│   └── database.js             ← mongoose.connect() wrapper, exported as a Promise
│
├── views/                       ← EJS templates (see Section 16)
│   ├── Eco.ejs                  ← landing page (feedback form lives here)
│   ├── signin.ejs / signup.ejs  ← auth forms
│   ├── user.ejs                  ← post-login dashboard
│   ├── profile.ejs               ← read-only profile view
│   ├── editProfile.ejs           ← edit profile form
│   ├── mainScene.ejs              ← ★ the actual game canvas + HUD + chat
│   ├── verifyOtp.ejs              ← admin CREDENTIAL entry form (name/email/password) — misleadingly named
│   ├── otp.ejs                    ← admin OTP DIGIT entry form (6 boxes)
│   ├── error.ejs                  ← generic error page
│   ├── Sea.ejs / dil.ejs          ← experimental scenes, see Section 19
│
├── public/                       ← static assets served at `/`
│   ├── players.js                 ← ★ CANONICAL game client logic (loaded by mainScene.ejs)
│   ├── alphaplayers.js            ← legacy client paired with alphaserver.js
│   ├── betasafeplayers.js         ← legacy client (client-authoritative physics experiment)
│   ├── protosafe.js               ← legacy client paired with serversafe.js
│   ├── heartbeat.js / load.js     ← unfinished "heartbeat" experiment for dil.ejs
│   ├── *.glb                      ← 3D model assets (cat/dog memes) used by some legacy clients
│   ├── three.js                   ← local copy of Three.js (current scene loads Three.js from CDN instead)
│   └── css/                       ← stylesheets
│
├── images/                        ← Multer upload destination + served at /images (gitignored)
├── Daily-plan                     ← project notes (not part of the app)
└── node_modules/
```

> ★ marks the files that are actually wired together and running when you do `npm start`.

---

## 5. Quick Start (Run the existing project)

```bash
# 1. Install dependencies
npm install

# 2. Make sure MongoDB and Redis are reachable.
#    Easiest path — use the bundled compose file for local Mongo + Redis:
docker compose -f docker.yaml up -d

# 3. Create/update your .env (see Section 6 for every variable).
#    NOTE: if you used docker.yaml, MONGO_DB_URI should point at the local
#    container, e.g.:
#    MONGO_DB_URI="mongodb://admin:qwerty@localhost:27017"
#    REDIS_URL="redis://localhost:6379"

# 4. Start the app (nodemon auto-restarts on file changes)
npm start
```

Then open **http://localhost:3000** (or whatever `PORT` you set) in a browser.

To test the multiplayer room system, open the game in **two different browser sessions** (e.g. one normal window + one incognito window, or two different browsers) and sign up/sign in as two different users, then both navigate to the game. The server pairs the first two connected sessions into a room (`maxCapacity = 2`).

---

## 6. Environment Variables Reference

Create a `.env` file at the project root with these keys (values below are **placeholders** — use your own):

```env
# --- Database ---
MONGO_DB_URI="mongodb+srv://<user>:<password>@<cluster-host>"

# --- Redis (used by the admin OTP flow) ---
REDIS_URL="redis://localhost:6379"

# --- Sessions & tokens ---
SESSION_SECRET="replace-with-a-long-random-string"
JWT_SECRET="replace-with-a-different-long-random-string"
JWT_EXPIRES_IN="1h"
NODE_ENV="development"

# --- HTTP port ---
PORT=3000
# PORT2 is declared in some docs/legacy code but is NOT actually
# read anywhere in server.js — only PORT is used. Safe to omit.

# --- Email (SendGrid SMTP) ---
SGKEY="SG.your-sendgrid-api-key"

# --- Admin login (used by controllers/admin.js) ---
ADMIN_NAME="choose-an-admin-username"
ADMIN_PASSWORD="choose-a-strong-admin-password"
```

| Variable | Read by | Purpose |
|---|---|---|
| `MONGO_DB_URI` | `util/database.js` | Full MongoDB connection string |
| `REDIS_URL` | `controllers/admin.js` | Redis connection string for OTP storage (falls back to `redis://localhost:6379` if unset) |
| `SESSION_SECRET` | `server.js` (`express-session`) | Signs the session cookie |
| `JWT_SECRET` | `controllers/auth.js`, `controllers/admin.js` | Signs/verifies the `jwt` auth cookie — **shared between player login and admin login** |
| `JWT_EXPIRES_IN` | same as above | Token lifetime, e.g. `"1h"` |
| `NODE_ENV` | `controllers/auth.js`, `controllers/admin.js` | When `"production"`, the `jwt` cookie is marked `secure` (HTTPS-only) |
| `PORT` | `server.js` | Port the HTTP server listens on |
| `SGKEY` | `controllers/auth.js`, `controllers/admin.js` | SendGrid API key, used as the SMTP password (SMTP username is the literal string `apikey`) |
| `ADMIN_NAME` / `ADMIN_PASSWORD` | `controllers/admin.js` | Hardcoded credential check for `/admin/verify/otp` (compared with `===`, no hashing — see [Known Issues](#21-known-bugs-quirks--gotchas)) |

> All variables must be defined in `.env` at the project root. `dotenv.config()` is called independently in `server.js`, `util/database.js`, and `controllers/admin.js`.

---

## 7. npm Dependencies — what's actually used

`package.json` declares more packages than the code imports. Cross-referencing every `require(...)` in the codebase against `package.json`:

**Actually used:**

| Package | Used in |
|---|---|
| `express` | `server.js` |
| `express-session` | `server.js` |
| `connect-flash` | `server.js`, read via `req.flash()` in `controllers/auth.js` |
| `body-parser` | `server.js` |
| `cookie-parser` | `server.js` |
| `multer` | `server.js` |
| `socket.io` | `server.js` |
| `mongoose` | `util/database.js`, `models/*.js` |
| `dotenv` | `server.js`, `util/database.js`, `controllers/admin.js` |
| `bcryptjs` | `controllers/auth.js` (hashing & comparing passwords) |
| `jsonwebtoken` | `controllers/auth.js`, `controllers/admin.js` |
| `nodemailer` | `controllers/auth.js`, `controllers/admin.js` |
| `ioredis` | `controllers/admin.js` |
| `ejs` | view engine (`server.js`) |
| `nodemon` | `npm start` script |

**Declared but NOT imported anywhere in the code** (dead weight in `package.json` — safe to remove, or were leftover experiments):

- `bcrypt` (the C++-bound version — `bcryptjs` is what's actually used)
- `bun`
- `connect-mongo` (would make sense as a production session store, but isn't wired up — sessions are in-memory)
- `cookie` (note: `cookie-parser` *is* used, this is the separate low-level `cookie` package)
- `flash` (note: `connect-flash` *is* used, this is a different unrelated package)
- `openai`
- `parser`
- `redis` (the official `redis` client — `ioredis` is what's actually used)
- `socket.io-client` (only relevant for Node-to-Node socket testing, not used)
- `ws`

**Used but NOT declared in `package.json`:**

- `cors` — `server.js` calls `require('cors')`. It currently resolves because `cors` is a *transitive* dependency of `engine.io` (a Socket.IO dependency) and npm happens to hoist it to the top-level `node_modules`. This is fragile — a different npm version or dependency tree could leave `cors` unresolvable. **Fix:** run `npm install cors --save` to declare it explicitly.

---

## 8. Database Layer (MongoDB / Mongoose)

### Connection (`util/database.js`)

```javascript
const mongoOptions = {
    serverSelectionTimeoutMS: 30000,
    connectTimeoutMS: 30000,
    socketTimeoutMS: 45000,
    maxPoolSize: 10,
    minPoolSize: 2,
    retryWrites: true
};
const ConnectDB = mongoose.connect(process.env.MONGO_DB_URI, mongoOptions)
```

- Exports the **Promise** returned by `mongoose.connect()`.
- `server.js` calls `ConnectDB.then(...).catch(...)` purely for logging — **the HTTP server does NOT wait for the DB connection before calling `server.listen()`** (the `.listen()` call happens earlier in the file, outside the `.then()`). This means the app starts accepting HTTP requests immediately even if MongoDB hasn't connected yet; requests that hit the DB before it's ready will fail/hang until Mongoose reconnects.
- `mongoose.connection.on('connected'|'disconnected'|'reconnected', ...)` are logged for visibility.

### `user` schema (`models/user.js`)

```javascript
const userSchema = new Schema({
    name: String,
    email: String,
    password: String,            // bcrypt hash, never plaintext
    imageUrl: { type: String, required: true },
    gamesplayed: Number,
}, { timestamps: true });
```

- Collection name: `users` (Mongoose pluralizes `'user'`).
- `imageUrl` is the only schema-required field — **signup is blocked at the controller level if no file was uploaded** (checked before this schema even runs).
- No unique index on `name` or `email` — duplicate checks are done manually in the controller with `findOne()`, which is not race-condition-safe under concurrent signups.

### `feedback` schema (`models/feedback.js`)

```javascript
const feedbackSchema = new Schema({
    name: { type: String, required: true },
    feedback: { type: [String], required: true },   // array — one doc per name, multiple messages appended
}, { timestamps: true });
```

- Collection name: `feedbacks`.
- One document per unique `name` value; submitting the landing-page feedback form again with the same name **appends** to the `feedback` array instead of creating a new document (see `postHomepage` in [Section 12](#12-user-controller-deep-dive)).

---

## 9. Server Entry Point — `server.js`

### Startup sequence

```
dotenv.config()
  → express()                      creates the app
  → http.createServer(app)         wraps Express so Socket.IO can share the port
  → socketIo(server, {cors:{origin:'*'}})
  → middleware pipeline registered (see below)
  → io.use(session-sharing middleware)   ← lets socket handlers read req.session
  → io.on('connection', ...) registered  ← all multiplayer logic (Section 14)
  → server.listen(PORT)
  → ConnectDB.then(log).catch(log)        ← does NOT block server.listen()
```

### Middleware pipeline (registration order, top to bottom)

```javascript
app.use(cors());                                   // allow all origins
app.set('view engine', 'ejs');
app.set('views', 'views');
app.use(bodyParser.urlencoded({ extended: false })); // parse HTML form POST bodies
app.use(cookieParser());                             // needed to read req.cookies.jwt
app.use(multer({ storage, fileFilter }).single('image')); // parses multipart/form-data GLOBALLY
app.use(express.json());                             // JSON bodies
app.use(session({ secret: SESSION_SECRET, resave:false, saveUninitialized:false }));
app.use(flash());
app.use(express.static('public'));                   // serves /public/* at /
app.use('/images', express.static('images'));        // serves uploaded photos
app.use(userRoutes);
app.use(authRoutes);
app.use(adminRoutes);
```

> **Important quirk:** `multer().single('image')` is mounted **globally**, on every request, not scoped to the signup/edit-profile routes. This means every request — even a plain `GET /signin` — passes through Multer's multipart parser. It's harmless for non-multipart requests but is unconventional; the idiomatic pattern is to apply `multer` only on the specific POST routes that accept a file.

### Socket.IO session sharing

```javascript
io.use((socket, next) => {
    sessionMiddleware(socket.request, {}, next);
});
```

This reuses the same `express-session` middleware instance for incoming socket connections, so `socket.request.session.username` is available inside socket handlers — this is how the server knows *which logged-in user* owns a given socket connection without a separate auth handshake.

---

## 10. Routing Map (every route in the app)

### `routes/user.js`

| Method | Path | Middleware | Controller | Notes |
|---|---|---|---|---|
| GET | `/` | — | `getHomepage` | Landing page (`Eco.ejs`) |
| POST | `/` | — | `postHomepage` | Submits the feedback form |
| GET | `/user` | `isAuthenticated`, `verifyJwt` | `getuserpage` | Post-login dashboard |
| POST | `/user` | `isAuthenticated`, `verifyJwt` | `postuserpage` | Action dispatcher (profile/game/default) |
| GET | `/profile` | `verifyJwt` | `getProfile` | Read-only profile (data from session only) |

### `routes/auth.js`

| Method | Path | Middleware | Controller | Notes |
|---|---|---|---|---|
| GET | `/signup` | — | `getSignup` | Render signup form |
| POST | `/signup` | — | `postSignup` | Create account, send welcome email |
| GET | `/signin` | — | `getSignin` | Render signin form |
| POST | `/signin` | — | `postSignin` | Validate credentials, start session, issue JWT cookie |
| GET | `/mainScene` | `verifyJwt`, `isAuthenticated` | `getMainScene` | **Protected** — renders the game canvas |
| POST | `/mainScene` | — | `postLogout` | "Exit Sector" button — destroys session, clears cookie |
| GET | `/error` | — | `geterror` | Generic error page |
| GET | `/editProfile` | `verifyJwt`, `isAuthenticated` | `geteditProfile` | **Protected** |
| POST | `/editProfile` | `verifyJwt`, `isAuthenticated` | `posteditProfile` | **Protected** — updates name/image |

### `routes/admin.js`

| Method | Path | Middleware | Controller | Notes |
|---|---|---|---|---|
| GET | `/admin/verify/otp` | — | `getAdminotp` | Renders `verifyOtp.ejs` — the admin **credential** form (name/email/password) |
| POST | `/admin/verify/otp` | — | `postAdminotp` | Checks `ADMIN_NAME`/`ADMIN_PASSWORD`, generates OTP, stores in Redis, emails it |
| GET | `/verifyotp` | — | `getverifyotp` | Renders `otp.ejs` — the 6-digit OTP entry form |
| POST | `/verifyotp` | — | `postverifyotp` | Verifies OTP against Redis, issues session + JWT on success |
| GET | `/admin/dashboard` | **none** | `getadmindashboard` | ⚠️ **Not actually protected** — returns all feedback as JSON to anyone who requests it (see [Known Issues](#21-known-bugs-quirks--gotchas)) |

**Naming gotcha:** `getAdminotp`/`postAdminotp` (mounted at `/admin/verify/otp`) handle the *credential* step, while `getverifyotp`/`postverifyotp` (mounted at `/verifyotp`) handle the *OTP digits* step. The function names are effectively swapped relative to what they do — read the route table above, not the function names, to know what each endpoint does.

---

## 11. Authentication System Deep Dive

There are **two parallel auth mechanisms** active at once: a server-side **session** (`express-session`, in-memory by default) and a stateless **JWT** stored in an `httpOnly` cookie named `jwt`. Most protected routes check **both**.

### Signup flow — `POST /signup`

```
1. Multer has already parsed the uploaded file → req.file
   (saved to /images/<Date.now()>-<originalname>)
2. If no file present → 422 redirect to /error
3. userdata.findOne({ name }) → if found, redirect /signup (duplicate username)
4. userdata.findOne({ email }) → if found, redirect /signin (duplicate email)
5. bcrypt.hash(password, 12) → only the hash is stored
6. userdata.create({ name, email, password: hash, imageUrl, gamesplayed: 0 })
7. nodemailer sends a "Signup Succeded!" welcome email via SendGrid SMTP
8. redirect → /signin
```

### Signin flow — `POST /signin`

```
1. userdata.findOne({ email })
2. bcrypt.compare(password, user.password)
3. On match:
     req.session.isLoggedIn = true
     req.session.user        = <full Mongo user document>
     req.session.username    = user.name
     req.session.email       = user.email
     req.session.pswd        = user.password   (hash, reused later by editProfile)
     req.session.photo       = user.imageUrl
     req.session.games       = user.gamesplayed
     jwt.sign({ id: session.id, user: username, role: 'player' }, JWT_SECRET, { expiresIn })
     res.cookie('jwt', token, { httpOnly: true, secure: NODE_ENV==='production', sameSite: 'strict', maxAge: 3600000 })
     redirect → /user
4. On failure: req.flash('error', ...) → redirect /signin
```

### `verifyJwt` middleware

```javascript
1. Read req.cookies.jwt
2. Missing  → 401 JSON { message: 'JWT cookie not found' }
3. jwt.verify(token, JWT_SECRET)
4. Valid    → req.session.username = decoded.user; next()
5. Invalid/expired → 403 JSON { message: 'Invalid or expired token' }
```

### `isAuthenticated` middleware

```javascript
req.session.isLoggedIn truthy → next()
otherwise                     → redirect /signin
```

> Routes apply these two middlewares in **different orders** in different files (`auth.js` routes do `verifyJwt` then `isAuthenticated`; `user.js` routes do `isAuthenticated` then `verifyJwt`). Functionally this mostly doesn't matter since both must pass, but it means error responses differ depending on which route you hit first (a missing-cookie hit on `/user` redirects to `/signin` via `isAuthenticated` *before* `verifyJwt` even runs, while the same condition on `/mainScene` returns a raw 401 JSON from `verifyJwt` first).

### `getMainScene` — also updates `gamesplayed`

Every time `/mainScene` is rendered, the controller also does a **fire-and-forget**, **not-awaited** `findByIdAndUpdate` to increment `gamesplayed` by 1 — this means the counter can increment even on a page refresh, and there's a `console.log(totalgames)` bug where `totalgames` starts as `undefined` if `req.session.games` was never set (e.g. for users who signed up before `gamesplayed` existed in the schema), producing `NaN`.

### Logout — `POST /mainScene` (the "Exit Sector" button)

```javascript
req.session.destroy(() => {
    res.clearCookie('jwt');
    res.redirect('/');
});
```

### Edit profile — `POST /editProfile`

```
1. Check userdata.findOne({ name: newName }) — if taken, redirect back to /editProfile
2. userdata.findByIdAndUpdate(session.user._id, { name, email: session.email,
     password: session.pswd, imageUrl: '/images/'+newImage.filename, gamesplayed: session.games })
3. redirect → /editProfile
```

> Note: unlike the README's earlier draft claimed, this currently redirects back to `/editProfile`, **not** to `/signin` — the session is never refreshed with the new name, so the *displayed* username elsewhere in the UI can go stale until the user logs out and back in.

---

## 12. User Controller Deep Dive

### `getuserpage` — `GET /user`

Renders `user.ejs` with `pageTitle = req.session.username`. (Also does an un-awaited `userdata.findById(...)` purely for a debug `console.log` — the result is a dangling Promise, never used.)

### `postuserpage` — `POST /user`

Action dispatcher driven by a hidden/submit `action` form field:

```
action === "profile" → redirect /profile?tag=<username>
action === "game"    → redirect /mainScene?tag=<session.id>
else                 → redirect /user?tag=<username>
```

### `getProfile` — `GET /profile`

Renders `profile.ejs` using **only session data** (no DB round-trip):

```javascript
{ personname: session.username, personemail: session.email,
  personimage: session.photo, persongames: session.games }
```

### `getHomepage` / `postHomepage` — `GET/POST /`

- `getHomepage` renders `Eco.ejs` (landing page).
- `postHomepage` handles the feedback form (`name`, `email`, `feedback` fields — note `email` is collected by the form but **never read or stored** by the controller):

```
1. feedback.findOne({ name }) — if a record for this name exists:
     append the new message to its `feedback` array, save, redirect /
   else:
     create a new feedback doc { name, feedback: [message] }, redirect /
```

This means feedback is keyed by the **freeform name field** typed into the form, not by an authenticated user — anyone can submit feedback under any name, and two different real people typing the same name will have their messages merged into one document.

---

## 13. Admin Panel + Redis OTP Flow Deep Dive

This is a 4-step flow guarding access to the feedback dashboard with email-based two-factor login.

```
Browser                                              Server / Redis / Email
  │
  ├─ GET /admin/verify/otp ───────────────────────▶ render verifyOtp.ejs
  │                                                   (form: name, email, password)
  ├─ POST /admin/verify/otp ──────────────────────▶ compare name/password to
  │     {name, email, pswd}                          ADMIN_NAME / ADMIN_PASSWORD (plain ===)
  │                                                   │
  │                                          ┌────────┴─────────┐
  │                                       WRONG               CORRECT
  │                                          │                   │
  │                                  redirect back        otp = random 6-7 digit number
  │                                  to /admin/verify/otp  session.token = crypto.randomUUID()
  │                                                        redis.hset(session.token, {
  │                                                          name, email, savedOtp: otp,
  │                                                          attempts: 3, verified: false,
  │                                                          timeStamp: Date.now() })
  │                                                        redis.expire(session.token, 300)  // 5 min TTL
  │                                                        nodemailer → emails the OTP to `email`
  │                                                        redirect /verifyotp
  │
  ├─ GET /verifyotp ───────────────────────────────▶ render otp.ejs (6 digit-box UI)
  │
  ├─ POST /verifyotp  {otp} ───────────────────────▶ if !session.token → redirect /admin/verify/otp
  │                                                   savedOtp = redis.hget(session.token, "savedOtp")
  │                                                   │
  │                                          ┌────────┴─────────┐
  │                                        MATCH               NO MATCH
  │                                          │                   │
  │                            session.isLoggedIn = true   redis.hincrby(token,"attempts",-1)
  │                            session.adminName = name      attempts > 0 → redirect /verifyotp (retry)
  │                            jwt.sign({id:sessionID,        attempts <= 0 → redis.del(token)
  │                                       admin:name},                        403 JSON "Forbidden"
  │                                       JWT_SECRET, {expiresIn})
  │                            res.cookie('jwt', token, {httpOnly, sameSite:'strict', maxAge:1h})
  │                            redis.del(session.token)
  │                            redirect /admin/dashboard
  │
  └─ GET /admin/dashboard ─────────────────────────▶ feedbackSchema.find() → 200 JSON dump
                                                       ⚠️ NO auth middleware is applied to this route —
                                                       anyone with the URL can read all feedback,
                                                       even without ever passing the OTP step.
```

### Important details

- The OTP is a **6-7 digit** number: `Math.floor(Math.random()*1000000 + Math.random()*100000)` — note this can occasionally produce a 7-digit number (up to ~1,099,999), while the UI only has **6 digit boxes**, which would make a 7-digit OTP impossible to enter correctly. This is a real edge-case bug.
- The `jwt` cookie name is **reused** between regular player login (`controllers/auth.js`) and admin login (`controllers/admin.js`). Logging in as admin will overwrite a player's `jwt` cookie and vice versa, since cookies are scoped per-name/per-domain, not per-role.
- Redis key = `req.session.token` (a UUID), with a hash value containing the OTP, attempt counter, and metadata. TTL is 300 seconds — if the user doesn't complete the OTP step within 5 minutes, the Redis key auto-expires and `/verifyotp` will fail with no token found.
- `getadmindashboard` has **no middleware** — this is the most significant security gap in the codebase. If you build on this, add `verifyJwt`/an admin-role check to that route before deploying anywhere real.

---

## 14. Real-Time Multiplayer — Socket.IO + the `World` Tick Loop

`server.js` is **server-authoritative**: all physics (movement, gravity, collisions, health, death/respawn) happen on the server in a `World` object keyed by room ID, then broadcast to clients. This is the current, canonical multiplayer model (contrast with the legacy client-authoritative experiments in [Section 19](#19-legacy--experimental-files-not-used-by-npm-start)).

### Connection & room assignment

```javascript
io.on('connection', socket => {
  if (!socket.request.session.username) { socket.disconnect(true); return; }  // must be logged in
  const username = socket.request.session.username;

  if (activeUsers.has(username)) {
    io.to(socket.id).emit('duplicate', {...});   // blocks a 2nd tab/session for the same user
  } else {
    activeUsers.set(username, socket.id);
    socket.emit('identity', { me: username });

    // find a room with space, else create a new one
    for (const i in rooms) if (rooms[i].length < maxCapacity) { assignedroomId = i; break; }
    if (!assignedroomId) { assignedroomId = Math.random().toString(36).slice(2); rooms[id]=[]; World[id]={}; }

    World[assignedroomId][username] = {
      playerName: username, id: socket.id,
      health: 50, relicscore: 0,
      x: rand(0,10), y: 0, z: rand(0,10), r: 1, lives: 5,
      moveUp:false, moveDown:false, moveRight:false, moveLeft:false, moveForward:false, moveBackward:false,
    };

    rooms[assignedroomId].push({ socketId: socket.id, user: username });
    playerlist[assignedroomId].push({ socketId: socket.id, Name: username });
    socket.roomId = assignedroomId;
    // ... event handlers registered below, scoped to this connection ...
  }
});
```

`maxCapacity = 2` — each room only holds 2 players. A 3rd connecting player starts a brand-new room.

### Client → Server events

| Event | Payload | Effect |
|---|---|---|
| `join-room` | — | `socket.join(roomId)`. If room is now full, emits `start match` to the room. Always emits `chat message` (system "X has joined!") and `lobby-update` (full squad + world state) to the room. |
| `chat message` | `{msg, username}` | Re-broadcast to everyone else in the room via `socket.to(roomId).emit(...)` |
| `start typing` / `stop typing` | — | Re-broadcast to the rest of the room (drives the "X is typing..." UI) |
| `moveUp` / `moveDown` / `moveLeft` / `moveRight` / `moveForward` / `moveBackward` | — | Sets the corresponding boolean flag to `true` on that player's `World` entry |
| `moveUpstop` / `moveDownstop` / ... | — | Sets the corresponding flag back to `false` |
| `disconnect` | — | Removes the player from `rooms`, `playerlist`, `activeUsers`, and `World`; emits `leave-room` to the room |

### Server → Client events

| Event | Payload | When |
|---|---|---|
| `identity` | `{me: username}` | Once, right after connecting |
| `duplicate` | `{message}` | If this username already has an active socket |
| `start match` | `{msg: [...], roomId}` | When the 2nd player joins a room (room becomes full) |
| `chat message` | `{username, msg}` | Relayed chat, or system join/leave notices |
| `start typing` / `stop typing` | `{username, userId}` | Relayed typing indicator |
| `lobby-update` | `{squad, worldss}` | Full player list + world state for the room, sent on `join-room` |
| `leave-room` | `{left, id, msg, username}` | When someone disconnects |
| `update-movement` | `{worldstate, deadstate}` | Broadcast **every server tick** (33ms) — the entire room's current physics state |

### The `World.tick()` game loop — `setInterval(tick, 33)` (~30 ticks/sec)

For every room, for every player with a movement flag set:

```
1. willcollide(roomId, playerA, playerB, v=15, delta, direction)
     → checks if moving playerA by (v * delta) along `direction` would put it
       within (rA + rB) Euclidean distance of playerB (sphere-style collision, r=1 each)
2. If a collision would occur with ANY other player in the room:
     - the OTHER player (the one being "hit") loses 1 health
     - if health <= 0: lose 1 life; if lives hit 0 → mark as dead
         (added to deadPlayers[roomId], removed from World[roomId] and activeUsers)
       else: health is reset to lives * 10
     - the MOVING player's position does NOT update this tick (blocked)
3. If no collision: position updates by (v * delta) in the requested direction
4. gravity(roomId, id, delta): if y > 0, y -= 9.8 * delta (always applied, every player, every tick)
5. After processing all 6 movement directions for all players in the room:
     io.to(roomId).emit('update-movement', { worldstate: World[roomId], deadstate: deadPlayers[roomId] })
6. deadPlayers[roomId] is cleared after broadcasting (it's a one-tick "this player just died" signal)
```

So **walking into another player damages them**, not you — moving into someone is the attack mechanic. There is no explicit win condition coded server-side (no "last player standing wins" message) — the client just removes dead players' meshes from the scene.

---

## 15. Game Frontend — Three.js Scene (`public/players.js`)

This is the script loaded by `mainScene.ejs` and is the canonical client-side renderer.

### Scene setup

| Object | Detail |
|---|---|
| `THREE.Scene` | background color `0x020b04` (near-black jungle green), `FogExp2` density `0.014` |
| Lighting | `AmbientLight(0xffffff, 0.12)`, `HemisphereLight` (sky `0x4ade80` / ground `0x14532d`), 3 `PointLight`s (lime, teal, gold) |
| Camera | `PerspectiveCamera(75°, aspect, 0.1, 1000)` |
| Label renderer | `CSS2DRenderer` overlaid as a fixed, pointer-events:none DOM layer, z-index 10 |
| Floor | `PlaneGeometry(200,200)`, emissive dark-green material |
| Grid | `GridHelper(200,50)` (lime/dark-green), faint opacity |
| Arena ring | glowing `TorusGeometry(101, 0.25, 8, 120)` border |
| Center disc | `CircleGeometry(2,32)`, lime, semi-transparent |
| Ground mist | 400 `THREE.Points`, slowly rotating/bobbing |
| Fireflies | 120 `THREE.Points`, gold, drifting/pulsing |
| Trees | procedurally generated (`makeTree(x,z)`): cylinder trunk + 2-3 stacked cone "canopy" layers + optional hanging vine. 38 placed in a ring around the arena perimeter (radius ~88±6) plus 8 scattered inside (radius 55-75). |
| Ferns | procedurally generated (`makeFern(x,z)`): 5 randomly-angled plane "leaves" per fern. 60 scattered around the arena (radius 12-88). |

### `Playeractions` class — per-player avatar

Each connected player gets a **humanoid low-poly figure** built from primitives (not the `.glb` models — those are only used by legacy clients):

- Head: `BoxGeometry(1,1,1)`, Body: `BoxGeometry(1.2,1.5,0.7)`, 2 arms: `BoxGeometry(0.35,1.3,0.35)`, 2 legs: `BoxGeometry(0.4,1.4,0.4)` — all sharing one `MeshLambertMaterial`.
- **Color is deterministic per name**: `hue = sum(charCodes of name) % 360`, then `hsl(hue, 80%, 55%)` — the same username always renders the same color.
- Two `CSS2DObject` labels float above the figure: name tag (y=2) and HP tag (y=4), styled with a "data terminal" look (`AK` palette constants at the top of the file).
- `tickAnimation(dt)` runs every frame and is purely **cosmetic/client-side** — it does *not* drive movement (the server already decided position). It:
  - Detects movement by comparing current vs. previous tick's x/z (`speed = sqrt(dx²+dz²)`)
  - If moving: swings arms/legs in a walk cycle (`movePhase += dt*7.5`, `sin(movePhase)*0.6`) and smoothly rotates the figure to face its direction of travel
  - If still: eases limbs back to rest pose

### Socket event handling (client side)

```javascript
socket.on('identity', d => myusername = d.me);
socket.on('lobby-update', d => {
  // for every player in the squad not yet rendered locally, instantiate a Playeractions
  // using the matching entry from worldroom (data.worldss) for initial x/y/z/health/lives
});
socket.on('update-movement', d => {
  // for every player in worldstate: copy x/y/z/health/lives onto the local object,
  //   update the HP label text, snap the mesh to the new position (no client-side interpolation —
  //   movement appears as discrete ~33ms steps, smoothed only by the eye/screen refresh)
  // for every name in deadstate: dispose geometry/materials, remove from scene, delete from `players`
});
socket.on('leave-room', ({left}) => destroy & remove that player);
socket.on('duplicate', () => socket.disconnect(true); window.location.href='/user';  // bounced back to dashboard
```

### Keyboard controls

```javascript
keyMap = { u:'moveUp', d:'moveDown', r:'moveRight', l:'moveLeft', f:'moveForward', b:'moveBackward' }
keydown → socket.emit(action, {...})        // tells server to start moving
keyup   → emits ALL 6 "...stop" events      // tells server to stop ALL movement, regardless of which key was released
```

> Note: `keyup` doesn't target the specific key released — it stops *every* direction on *any* key release. This is harmless for single-key play but means you can't hold two movement keys at once and release just one; releasing either stops both.

### Camera follow + render loop

```javascript
function animate(timestamp) {
  requestAnimationFrame(animate);
  // ambient environment animation: mist drift, firefly twinkle/bob, gold light pulse
  // run tickAnimation(dt) on every player (walk-cycle limbs)
  if (players[myusername]) {
    const offset = new THREE.Vector3(0, 7, -18);
    camera.position.lerp(myPlayerPos + offset, 0.06);   // smooth chase camera
    camera.lookAt(myPlayerPos + (0,1.5,0));
  }
  renderer.render(Scene, camera);
  labelRenderer.render(Scene, camera);
}
```

`renderer.setPixelRatio(0.55)` — intentionally rendered below native device pixel ratio for performance (slightly blurry but cheaper to render).

---

## 16. Views (EJS Templates) Reference

| File | Route(s) | Purpose |
|---|---|---|
| `Eco.ejs` | `GET /` | Landing/marketing page + feedback form (POSTs to `/`) |
| `signup.ejs` | `GET /signup` | Registration form: `Name`, `email`, `Pswd`, `image` (file, required), `multipart/form-data` |
| `signin.ejs` | `GET /signin` | Login form: `email`, `Pswd` |
| `editProfile.ejs` | `GET /editProfile` | Edit form: `Name`, `image` (file, required) |
| `user.ejs` | `GET /user` | Dashboard with a form posting `action=profile` or `action=game` |
| `profile.ejs` | `GET /profile` | Read-only display of session-derived name/email/photo/games |
| `mainScene.ejs` | `GET /mainScene` | The game: `#gameCanvas`, HUD (exit button, sector name, pilot tag), chat panel, particle-effects layer, loads Socket.IO + Three.js (CDN) + `/players.js` |
| `verifyOtp.ejs` | `GET/POST /admin/verify/otp` | Admin credential form: `name`, `email`, `pswd` |
| `otp.ejs` | `GET/POST /verifyotp` | 6 separate digit `<input>` boxes (`#d0`-`#d5`) with auto-advance-on-type, backspace-to-previous, and paste-splitting JS; values are concatenated into a hidden `#otpHidden` field (`name="otp"`) before submit |
| `error.ejs` | `GET /error` | Generic "something went wrong" page (note: has a duplicated stray `</body></html>` at the end — harmless but invalid HTML) |
| `Sea.ejs`, `dil.ejs` | not routed by `server.js` (legacy `alphaserver.js`/`serversafe.js` routes) | Experimental scenes — see Section 19 |

### `mainScene.ejs` notable implementation details

- **Script load order matters**: `/socket.io/socket.io.js` → inline `const socket = io()` + chat wiring → Three.js core (CDN) → `CSS2DRenderer.js` (CDN) → `GLTFLoader.js` (CDN, loaded but unused by `players.js`) → `/players.js` last (depends on both `THREE` and `socket` being defined globally).
- **Atmosphere is a stack of `position:fixed; pointer-events:none` CSS layers** on top of the canvas: pixel grid overlay, 3 blurred drifting color blobs, a particle canvas (55 rising colored squares, pure 2D canvas — independent of Three.js), a chromatic-aberration strip, a vignette, scanlines, and a cyan corner-frame — purely decorative, in front of the WebGL canvas but behind the HUD (`z-index:20`, always topmost).
- **Known HTML issues** (harmless, browsers auto-correct): the `#exit` id is reused on both the logout button and possibly another control — `document.getElementById('exit')` only ever returns the first match; the `.chat-txt` `</div>` is unclosed before `</body>`.
- `OrbitControls.js` is **not loaded** in the current `mainScene.ejs` script list (it was loaded in the legacy `Sea.ejs`) — the chase camera in `players.js` is fully manual (`lerp`), so this is consistent.

---

## 17. File Uploads — Multer

```javascript
const fileStorage = multer.diskStorage({
  destination: (req, file, cb) => cb(null, 'images'),
  filename:    (req, file, cb) => cb(null, Date.now() + '-' + file.originalname),
});
const fileFilter = (req, file, cb) => {
  cb(null, ['image/png','image/jpg','image/jpeg'].includes(file.mimetype));
};
app.use(multer({ storage: fileStorage, fileFilter }).single('image'));
```

- Accepts a single field named **`image`**.
- Files land in `/images/<timestamp>-<originalFilename>` and are served statically at `/images/<filename>`.
- The DB stores only the path string (`imageUrl: '/images/<filename>'`), never the binary.
- If `fileFilter` rejects a file (wrong mimetype), Multer silently drops it (`cb(null, false)`) rather than erroring — the signup controller's "no image" check (`if (!image)`) is what actually catches this and redirects to `/error`.
- `images/` is `.gitignore`d, so uploaded photos are **not** part of the git history (the many sample files currently in `images/` are pre-existing local uploads from prior testing).

---

## 18. Email — Nodemailer + SendGrid

Both `controllers/auth.js` and `controllers/admin.js` independently construct their own transporter:

```javascript
nodemailer.createTransport({
  host: 'smtp.sendgrid.net',
  port: 587,
  auth: { user: 'apikey', pass: process.env.SGKEY },   // literal string 'apikey' is correct for SendGrid SMTP
});
```

| Trigger | From | Subject | Body |
|---|---|---|---|
| Successful signup | `aravlead@gmail.com` (hardcoded) | "Signup Succeded!" | `<h1>Welcome to pixelfantasy!</h1>` |
| Admin OTP issued | `aravlead@gmail.com` (hardcoded) | "OTP SENT" | `<h1>{otp}!</h1>` |

> The `from` address is hardcoded in both controllers — to actually send via SendGrid, that address must be a **verified sender** on the SendGrid account that owns `SGKEY`, or sends will be rejected.

---

## 19. Legacy / Experimental Files (not used by `npm start`)

`package.json`'s `"main"` and `"start"` script both point at `server.js` only. The following files are **earlier iterations kept in the repo** for reference but are not imported by, or runnable via, the current entry point. Each pairs a server variant with a matching client script:

| Server file | Paired client (`public/`) | Paired view | Physics model | Notable difference from canonical |
|---|---|---|---|---|
| `alphaserver.js` | `alphaplayers.js` | (none routed) | Server-side, flat `infoBox` (no per-room World object — global player dict instead) | Simpler room logic, no per-room isolation of physics state |
| `serversafe.js` | `protosafe.js` | `Sea.ejs` (loads `protosafe.js`, missing `socket.io.js` script tag — would throw `socket is not defined`) | **Client-authoritative** — browser computes physics, emits `update-movement`/`update health` to server, server just relays | Includes a "relic" pickup mechanic (`start match` spawns 6 random sphere relics) not present in the canonical game |
| (none — standalone client experiment) | `betasafeplayers.js` | not routed | Client-authoritative, accumulates a rolling 3-position history (`movementdynamics`) per player intended for a `playerpositions` socket event (matches the architecture described informally in earlier project notes, but no current server file consumes this event) | — |
| (none) | `public/load.js` + `public/heartbeat.js` | `dil.ejs` (routed only via legacy `alphaserver.js`/`serversafe.js`, not `server.js`) | Unfinished — `heartbeat.js` references a `World` class with an empty `tick()` and instantiates `new heartBeat(72)`, a class that **is never defined anywhere** in the file. This script would throw a `ReferenceError` if actually loaded. | Dead/incomplete experiment |

**Practical implication:** if you only ever run `npm start`, you will never execute any of the files in this table. They're documented here purely so you don't get confused finding multiple "servers" and "players.js"-like files in the repo and wonder which one is real, and so a future cleanup pass knows what's safe to delete.

---

## 20. Docker / docker.yaml

`docker.yaml` is a Docker Compose file that provisions **only the two stateful dependencies** — it does **not** containerize the Node app itself:

```yaml
services:
  mongo:
    image: mongo
    ports: ["27017:27017"]
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: qwerty     # ← change this for anything beyond local dev
  redis:
    image: redis
    ports: ["6379:6379"]
    command: ["redis-server", "--appendonly", "yes"]
    volumes: [redis-data:/data]
```

Run it with:

```bash
docker compose -f docker.yaml up -d
```

Then point your `.env` at the local containers:

```env
MONGO_DB_URI="mongodb://admin:qwerty@localhost:27017"
REDIS_URL="redis://localhost:6379"
```

The repo's `Dockerfile` exists but is **currently empty (0 bytes)** — the app itself has no working container image defined yet. If you want to containerize the Node process too, you'll need to write the `Dockerfile` from scratch (a minimal one would be: `FROM node:20-alpine`, copy `package*.json`, `npm ci`, copy the rest, `EXPOSE` your `PORT`, `CMD ["node","server.js"]`).

---

## 21. Known Bugs, Quirks & Gotchas

A consolidated list (also referenced inline above) — useful if you're picking this codebase up to extend it:

1. **Secrets committed to git** — see the [Security Warning](#%EF%B8%8F-security-warning--read-this-first) at the top. Highest priority fix.
2. **`/admin/dashboard` has no auth middleware** — anyone can `GET` it and dump all feedback as JSON without ever passing the OTP flow.
3. **Admin OTP can exceed 6 digits** but the entry UI only has 6 boxes — `Math.floor(Math.random()*1000000 + Math.random()*100000)` can produce up to 1,099,999.
4. **`cors` is used but not declared** in `package.json` — currently works only because it's hoisted as a transitive dependency of `engine.io`.
5. **`server.listen()` does not wait for MongoDB to connect** — the app can accept HTTP traffic before the DB is ready.
6. **Global `multer().single('image')` middleware** runs on every request, not just upload routes.
7. **`getMainScene`'s `gamesplayed` update is unawaited** and can compute `NaN` if `req.session.games` is `undefined`.
8. **No unique index** on `user.name`/`user.email` — duplicate-checks are TOCTOU-vulnerable under concurrent signups.
9. **The `jwt` cookie is shared** between regular player auth and admin auth — logging into one overwrites the other's cookie.
10. **`Sea.ejs` and `user.ejs` both load `/players.js`** (the canonical game client) but neither defines `const socket = io()` nor (for `Sea.ejs`) loads the Socket.IO client script — loading either of these pages as-is will throw a `ReferenceError: socket is not defined` partway through `players.js`. `user.ejs` does load `socket.io.js`, but never calls `io()`, so the same error occurs there too.
11. **`postHomepage`'s `email` form field is collected but never persisted** — only `name` and `feedback` are saved.
12. **Feedback is keyed by freeform `name`**, not an authenticated identity — collisions/spoofing are trivial.
13. **`error.ejs` has a stray duplicate `</body></html>`** at the end of the file.
14. **`Dockerfile` is empty** — no working app container image exists yet.
15. **`heartbeat.js`/`load.js` reference an undefined `heartBeat` class** — this script would crash immediately if ever loaded (it currently isn't, by any routed view in `server.js`).

---

## 22. Rebuilding This Project From Scratch (step-by-step)

If you want to recreate the **canonical** app (i.e. `server.js` + `players.js` + the routes/controllers/models described above) from an empty folder, follow these steps in order.

### Step 1 — Init the project

```bash
mkdir echoes-of-oblivion && cd echoes-of-oblivion
npm init -y
```

### Step 2 — Install dependencies

```bash
npm install express express-session connect-flash body-parser cookie-parser \
  multer mongoose dotenv bcryptjs jsonwebtoken nodemailer socket.io ioredis cors ejs
npm install --save-dev nodemon
```

Add to `package.json`:

```json
"main": "server.js",
"scripts": { "start": "nodemon server.js" }
```

### Step 3 — Create the folder layout

```bash
mkdir controllers routes models util views public images
```

### Step 4 — Database helper

Create `util/database.js` exporting the `mongoose.connect(...)` promise (see [Section 8](#8-database-layer-mongodb--mongoose) for the exact options object).

### Step 5 — Models

Create `models/user.js` and `models/feedback.js` with the schemas in [Section 8](#8-database-layer-mongodb--mongoose).

### Step 6 — Controllers

Create `controllers/auth.js`, `controllers/user.js`, `controllers/admin.js` implementing the exported functions listed in [Sections 11-13](#11-authentication-system-deep-dive). Pay attention to:
- Hashing passwords with `bcrypt.hash(pw, 12)` before saving, comparing with `bcrypt.compare`.
- Signing JWTs with `jwt.sign(payload, JWT_SECRET, {expiresIn})` and setting them as an `httpOnly`, `sameSite:'strict'` cookie named `jwt`.
- Wiring a SendGrid `nodemailer` transporter (`host:'smtp.sendgrid.net', port:587, auth:{user:'apikey', pass:SGKEY}`).
- For the admin flow: generate a numeric OTP, store it in Redis under a random session token with a 300s TTL via `ioredis`'s `hset`/`expire`, email it, and verify with `hget` + an attempts counter via `hincrby`.

### Step 7 — Routes

Create `routes/auth.js`, `routes/user.js`, `routes/admin.js` mapping each path to its controller function, applying `verifyJwt`/`isAuthenticated` to protected routes (see the tables in [Section 10](#10-routing-map-every-route-in-the-app)).

### Step 8 — `server.js`

Wire up, **in this order**: `dotenv.config()` → `express()` → `http.createServer(app)` → `socketIo(server, {cors:{origin:'*'}})` → `cors()` → view engine `ejs` → `bodyParser.urlencoded` → `cookieParser()` → `multer(...).single('image')` → `express.json()` → `session({...})` → `flash()` → static middleware for `public/` and `/images` → mount the three route modules → `io.use(sessionMiddleware-wrapper)` → the `io.on('connection', ...)` handler with the room/`World`/tick-loop logic from [Section 14](#14-real-time-multiplayer--socketio--the-world-tick-loop) → `setInterval(tick, 33)` → `server.listen(PORT)` → `ConnectDB.then/catch` for logging.

### Step 9 — Views

Build EJS templates for every route rendered (see [Section 16](#16-views-ejs-templates-reference) for exactly which fields/forms each one needs). At minimum: `Eco.ejs`, `signup.ejs`, `signin.ejs`, `user.ejs`, `profile.ejs`, `editProfile.ejs`, `mainScene.ejs`, `verifyOtp.ejs`, `otp.ejs`, `error.ejs`.

For `mainScene.ejs` specifically: a `<canvas id="gameCanvas">`, an inline `const socket = io();`, then load (in order) Three.js r128, `CSS2DRenderer.js`, and finally your `/players.js`.

### Step 10 — Client game logic

Create `public/players.js` implementing the scene setup, `Playeractions` class, and socket event handlers from [Section 15](#15-game-frontend--threejs-scene-publicplayersjs).

### Step 11 — Environment

Create `.env` with the variables from [Section 6](#6-environment-variables-reference), using **your own freshly-generated secrets**, not copy-pasted from anywhere public.

### Step 12 — Run it

```bash
docker compose -f docker.yaml up -d   # if using the bundled Mongo+Redis compose file
npm start
```

---

## 23. Troubleshooting

**`Error: connect ECONNREFUSED` to Redis** — `ioredis` defaults to `redis://localhost:6379`; either run Redis locally/via `docker.yaml`, or set `REDIS_URL` in `.env` to a reachable Redis instance. Note the admin OTP flow is the *only* feature that needs Redis — the rest of the app works without it.

**MongoDB connection issues** — confirm `MONGO_DB_URI` is correct and that your IP is allow-listed if using Atlas. Remember `server.listen()` does not wait for the DB (see [Known Issue #5](#21-known-bugs-quirks--gotchas)) — a "connected" log appearing late is expected; DB-dependent requests made before that log will fail.

**Signup email fails / "Yamete kudasai" 404 JSON response** — that JSON message is literally what `postSignup` returns when `transporter.sendMail()` resolves falsy. Verify `SGKEY` is valid and that the hardcoded `from: 'aravlead@gmail.com'` is a verified sender on that SendGrid account, or swap in your own verified address in `controllers/auth.js` and `controllers/admin.js`.

**`socket is not defined` in the browser console** — you opened `Sea.ejs` or `user.ejs` directly; both load `/players.js` without properly initializing `const socket = io()` first. Use `/mainScene` (after logging in) to play the actual game — see [Known Issue #10](#21-known-bugs-quirks--gotchas).

**OTP entry rejects a valid-looking code** — the generated OTP can be 7 digits but the UI only accepts 6 (see [Known Issue #3](#21-known-bugs-quirks--gotchas)). If this happens, just request a new OTP by going back through `/admin/verify/otp`.

**`Cannot find module 'cors'`** — run `npm install cors --save` (see [Section 7](#7-npm-dependencies--whats-actually-used)).

---

## License

ISC
