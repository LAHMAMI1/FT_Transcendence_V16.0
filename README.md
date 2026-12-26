# FT_Transcendence

The backend of a web platform, split into three small services behind an Nginx gateway. It handles accounts, Google sign-in, two-factor codes, profiles, friends, match results and live online status.

This is a project from the 42 curriculum, where the full subject is an online Pong platform. This repository holds the backend only: the game and the web interface are not here.

## How the parts connect

```mermaid
graph TD
    Client["Client"] -->|"HTTPS and WebSocket, port 443"| Gateway["Nginx gateway"]
    Gateway -->|"/auth"| Auth["auth-service"]
    Gateway -->|"/2fa"| TwoFA["twofa-service"]
    Gateway -->|"everything else, and /ws"| Management["management-service"]
    Auth -->|"new user"| Management
    Auth -->|"new user"| TwoFA
    TwoFA -->|"2FA turned on"| Auth
    Auth --> AuthDB[("SQLite")]
    TwoFA --> TwoFADB[("SQLite")]
    Management --> ManagementDB[("SQLite")]
```

| Part | What it does |
|---|---|
| `gateway` | The only public door. Ends HTTPS with a self-signed certificate it creates at first start, then passes each request to the right service. |
| `auth-service` | Registration, login and Google sign-in. Hashes passwords with Argon2 and signs the access tokens (JWT). |
| `twofa-service` | Two-factor codes, from an authenticator app (with a QR code) or by email. |
| `management-service` | Profiles, avatars, friend requests, match results, and online status over WebSocket. |

Each service has its own database and asks the others over HTTP when something changes.

## Logging in with two-factor codes

```mermaid
sequenceDiagram
    participant C as Client
    participant A as auth-service
    participant T as twofa-service
    C->>A: POST /auth/login (email, password)
    A-->>C: 2FA required, temporary token (5 minutes)
    C->>T: POST /2fa/totp/verify (temporary token, code)
    T-->>C: access token (1 hour)
```

Without 2FA, the login answers with the access token directly.

## Main routes

| Route | Purpose |
|---|---|
| `POST /auth/register`, `POST /auth/login` | Create an account, log in |
| `POST /auth/oauth2/google` | Log in with a Google ID token |
| `GET /2fa/totp/setup`, `POST /2fa/totp/enable`, `POST /2fa/totp/verify` | Authenticator app |
| `POST /2fa/email/enable`, `POST /2fa/email/setup`, `POST /2fa/email/verify` | Codes by email |
| `GET /profile/:userId`, `POST /profile/upload-avatar` | Profile and avatar |
| `POST /friend/send`, `PUT /friend/accept`, `PUT /friend/reject`, `GET /friend/all`, `DELETE /friend/remove` | Friends |
| `POST /match-history/create`, `GET /match-history/`, `GET /match-history/stats` | Match results |
| `GET /ws` | WebSocket: tells your friends when you come online or leave |

## Built with

TypeScript, Node.js 22, Fastify, Prisma, SQLite, Nginx and Docker Compose. An optional second Compose file adds Filebeat, Logstash, Elasticsearch and Kibana for logs.

## Run it

You need Docker with Docker Compose.

1. Create a `.env` file in the root folder. Google and email settings are only needed for those two features.

   ```env
   JWT_SECRET=a-long-random-text

   AUTH_DATABASE_URL=file:./auth.db
   MANAGEMENT_DATABASE_URL=file:./management.db
   TWOFA_DATABASE_URL=file:./twofa.db

   AUTH_SERVICE_URL=http://auth-service:3001
   MANAGEMENT_SERVICE_URL=http://management-service:3002
   TWOFA_SERVICE_URL=http://twofa-service:3003

   GOOGLE_CLIENT_ID=

   SMTP_HOST=
   SMTP_PORT=587
   SMTP_SECURE=false
   SMTP_USER=
   SMTP_PASS=
   ```

2. Install the packages and create the databases. You do this once, because Compose mounts the source folders over the ones in the images:

   ```bash
   for s in auth-service management-service twofa-service; do
     docker compose run --rm --no-deps $s sh -c "npm install && npx prisma generate && npx prisma db push"
   done
   ```

3. Start everything:

   ```bash
   docker compose up --build
   ```

The API answers on `https://localhost`. The certificate is self-signed, so your client will warn about it. `frontend/OAuth2Google.html` is a small test page that gives you a Google ID token.

## What's missing

- The Pong game and the web interface
- Automated tests
