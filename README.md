# UniThread

A private social network for a single university campus. Only students with a verified university e-mail address can join, so everyone you meet there studies at the same place.

I built it for students of the International University of Sarajevo. It runs at [unithread.app](https://unithread.app). Sign-up is limited to IUS students, so the screenshots below show the app with demo data.

<table>
  <tr>
    <td width="44%"><img src="docs/screenshots/feed.png" alt="Campus feed with a poll, a chart and a text post"></td>
    <td width="56%"><img src="docs/screenshots/anonymous-board.png" alt="Anonymous question board"><br><br><img src="docs/screenshots/messages.png" alt="Direct messages"></td>
  </tr>
</table>

## Features

- **Feed:** posts with photos, video, files and polls, threaded replies, votes, @mentions, bookmarks, faculty filters, and a ranking that balances popularity with freshness
- **Anonymous board:** ask and answer questions without your name attached
- **Clubs:** public or private, with roles, join requests, invitations, events, pinned posts and a live group chat
- **Direct messages:** read receipts, typing indicators, photos and files
- **Notifications:** live in the app, plus push notifications in the browser and on the phone
- **Made for phones too:** responsive layout, dark mode, and it can be installed on the home screen

## How anonymous posts work

Many apps store the author next to an "anonymous" post and simply hide the name. One forgotten check and the name leaks.

UniThread stores anonymous posts with **no author at all**. The link to the account is kept in a separate table, and the code that shows posts never loads an identity from it. A bug on a page can't leak a name the page never received. Automated tests check this by searching the actual server responses for the author's username and ID.

The only exception is a logged moderation procedure for posts that have been reported.

## Tech stack

| Part | Technology |
|------|------------|
| Frontend | Next.js 14, React 18, TypeScript, Tailwind CSS |
| Backend | Python 3.12, FastAPI, SQLAlchemy 2 (async), Alembic |
| Data | PostgreSQL 16, Redis 7 |
| Real time | WebSockets with Redis pub/sub, Web Push |
| Tests | pytest against a separate test database |
| Environment | Docker Compose |

## Architecture

```mermaid
flowchart LR
    B[Browser] -->|pages and /api| N[Next.js]
    N -->|/api| F[FastAPI]
    B <-->|WebSocket: chat, messages, notifications| F
    F --> P[(PostgreSQL)]
    F <-->|live events, rate limits| R[(Redis)]
    F --> U[Uploads]
```

Some decisions behind it:

- **One origin.** Next.js forwards API requests to FastAPI, so the login token can stay in an `httpOnly` cookie that page scripts can't read.
- **Sessions that really end.** Logging out or resetting a password also closes connections that are already open, such as a chat in another tab.
- **Uploads checked by content.** A file is accepted for what it is, not for what its name says.
- **One backend service.** At the size of a campus, a single well-tested service is easier to run than many small ones.

## Run it locally

You need Docker.

```bash
git clone https://github.com/BelmirG/uni-thread.git
cd uni-thread

# create your own local secrets
echo "SECRET_KEY=$(openssl rand -hex 32)" > .env
echo "ADMIN_KEY=$(openssl rand -hex 32)" >> .env

docker compose up --build
```

Open <http://localhost:3000> and register with any address ending in `@student.ius.edu.ba`. No e-mail is sent in development. The verification link appears in the backend log instead:

```bash
docker compose logs backend | grep verify-email
```

To allow other addresses, add `ALLOWED_EMAIL_DOMAINS=example.com` to `.env`. The interactive API documentation is at <http://localhost:8000/docs>.

### Tests

```bash
docker compose exec backend pytest -q
```

60 tests cover privacy, sessions, rate limits, permissions, blocking, clubs and events.

## About

Designed and built by [Belmir Grahić](https://github.com/BelmirG).

The code is public for reading. No license is granted for reuse.
