# 🕹️ ft_transcendence

**ft_transcendence** is a full-stack web application inspired by the classic Pong game. Built as the final project at 42 School, this project pushed us beyond our comfort zones, combining gameplay, real-time networking, authentication, DevOps practices, and modern security techniques.

We implemented both the mandatory base and several major modules, aiming for a complete, secure, and production-like platform.

---

## ▶️ Run it locally

You need [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Apple Silicon or Intel).

```bash
docker compose -f docker-compose.local.yml up --build
```

Then open **https://localhost** in Chrome. The certificate is self-signed, so choose **Advanced → Proceed to localhost** once.

- The first build takes a few minutes. The database starts empty, so sign up to create an account.
- To play an online match by yourself, sign up a second account in an Incognito window.
- Stop it with `Ctrl+C`. Add `docker compose -f docker-compose.local.yml down -v` to erase the database.
- "Continue with Google / 42" needs your own OAuth keys exported as `SOCIAL_AUTH_GOOGLE_OAUTH2_KEY` / `_SECRET` and `SOCIAL_AUTH_INTRA42_KEY` / `_SECRET`.
- 2FA codes are not emailed locally. Find them with `docker compose -f docker-compose.local.yml logs backend | grep "Generated OTP"`.

This setup is for your own machine only. It skips the WAF, Vault and ELK services of `docker-compose.yml`.

---

## 📌 Project Overview

- Multiplayer Pong game (1v1 and private matchmaking)
- Real-time gameplay using WebSockets
- User authentication with 2FA and OAuth2 (42 intra)
- Live chat, profiles, avatars, friend system
- Responsive SPA (React + TailwindCSS)
- Backend microservices using NestJS
- Advanced DevOps with container orchestration
- Strong emphasis on security (WAF, Vault, HTTPS, etc.)

---

## 🖼️ Frontend

- Built using **React**, **TypeScript**, and **TailwindCSS**
- Fully responsive SPA
- Real-time Pong game canvas with live multiplayer
- Smooth user navigation with router history
- WebSocket integration for live chat, game state, and matchmaking
- Features:
  - 2FA setup and login
  - Real-time global chat + DMs
  - Game invites via chat
  - Match history dashboard
  - Avatars, profiles, friends, stats

---

## 🧠 Backend

- Built using **Django** (python)
- Authentication:
  - OAuth2 (42 Intra)
  - Two-Factor Authentication (TOTP)
  - JWT with refresh token rotation
- WebSocket Gateway:
  - Game synchronization
  - Chat communication
  - Matchmaking logic
- Microservice architecture
- Postgresql
- RESTful API for user management and game data
- Secure password hashing (bcrypt)

---

## 🎮 Game Logic

- Pong logic runs **on the server**
- Canvas animation and input handled on client, but game state verified on backend
- 1v1 matchmaking (quick match + private invites)
- Tournament mode with registered usernames
- Identical paddle speed for fairness
- Power-ups and special modes available via customization module
- Optional **AI player** (non-A*), simulating limited human-like input

---

## 🛡️ Security

Security was treated as a **first-class priority**.

- 🔒 **WAF**: OpenAppSec Web Application Firewall with hardened configuration
- 🔐 **HashiCorp Vault**: For secure secret and token storage (2FA seeds, DB credentials)
- ✅ **Input validation**: Sanitization on both client and server
- 🔑 **HTTPS everywhere**: WebSockets over `wss://`, HTTPS enforced
- 🧠 **JWT-based Auth** with expiration, refresh token security, and route protection
- 🔁 **Rate limiting** and CSRF protections
- 👁️ Manual code reviews and ESLint static analysis

---

## ⚙️ DevOps

We treated the project like a real-world deployment-ready app.

- 🐳 **Dockerized**: Full stack is containerized and launched with a single command
- 🔁 **Docker Compose**: Orchestrates services: frontend, backend, DB, reverse proxy
- 🔐 **Vault secrets** injected at runtime, not stored in code
- 📊 **Monitoring & Logging** (DevOps modules):
  - **ELK stack** for structured log storage and querying
  - **Prometheus + Grafana** for system metrics and dashboards
- 📦 CI/CD: GitHub Actions for linting, testing, and Docker build

---

## 🧩 Modules Implemented

We completed the following official modules:

### ✅ Major Modules
- Backend with framework (**Django**)
- Standard user management (login, stats, profiles, avatars)
- Remote players via WebSocket
- Live chat system
- 2FA & JWT-based authentication
- WAF & Vault secrets management
- Microservices architecture
- Server-side Pong with API

### ✅ Minor Modules
- Frontend with Tailwind CSS
- Postgresql Database
- User/game stats dashboard
- Responsive design across devices
- Extended browser compatibility
- Multiple language support (i18n-ready)
- GDPR + account deletion support

---

## 🧪 Testing

- Frontend: React Testing Library + manual exploratory testing
- Backend: Jest + Supertest integration tests
- Manual edge case testing for gameplay, chat, and authentication flows

---

## 💬 Notes

This project represents months of work, learning new tech under real constraints, and pushing the limits of what we can build together as a team.  
It’s more than a Pong game — it’s a full-stack platform built from scratch with production-grade security and DevOps practices.

