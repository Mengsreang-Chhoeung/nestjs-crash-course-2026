# Bonus: Deploying to Sabay Cloud+ (Run App)

> **Note:** This is an optional bonus video, not one of the crash
> course's 9 parts — it assumes you've already built the project through
> [Part 9](09-architecture-review.md). It covers the basic Run App
> deployment flow only: a Dockerfile, pushing an image, and standing up
> one stack with a custom domain. Production concerns — secrets
> management, CI/CD, scaling, zero-downtime deploys — are deliberately
> out of scope here and are covered properly in the paid cohort.

## Table of Contents

1. [What You Need](#1-what-you-need)
2. [Writing the Dockerfile](#2-writing-the-dockerfile)
3. [Building and Pushing the Image](#3-building-and-pushing-the-image)
4. [Creating the Stack on Run App](#4-creating-the-stack-on-run-app)
5. [Adding a Custom Domain](#5-adding-a-custom-domain)
6. [Beginner Pitfalls](#6-beginner-pitfalls)

---

## 1. What You Need

- The finished project from [Part 9](09-architecture-review.md), or
  [`examples/task-management-api/`](../examples/task-management-api/README.md).
- A [Sabay Cloud+](https://cloud.sabay.com/) account with an active
  **Run App** plan (any tier — the smallest is enough for this walkthrough).
- A Docker Hub (or other registry) account to push an image to.
- Your own PostgreSQL database reachable from the internet — Run App
  hosts your **app container**, not a managed database. Any
  internet-reachable Postgres works (a managed provider, or your own
  server); provisioning one is outside this bonus video.

## 2. Writing the Dockerfile

Add a `Dockerfile` next to `package.json`:

```dockerfile
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN DATABASE_URL="postgresql://build:build@localhost:5432/build" npx prisma generate
RUN npm run build

FROM node:20-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
COPY prisma ./prisma
EXPOSE 3000
CMD ["node", "dist/main"]
```

Add a `.dockerignore` next to it, so your local dependencies, build
output, and `.env` secrets stay out of the image build:

```text
# .dockerignore
node_modules
dist
.env
src/generated
```

- `prisma.config.ts` requires `DATABASE_URL` even for `prisma generate`,
  which never connects to the database. The placeholder value satisfies it
  during the build and isn't saved in the image.
- The app already reads its port from `process.env.PORT` (see
  [`main.ts`](../examples/task-management-api/src/main.ts)) and connects
  to Postgres via `DATABASE_URL` — both get set as env vars on Run App,
  not baked into the image.
- Prisma's generated client lives in `src/generated/prisma` (see
  [Part 6](06-database-integration.md)), so `npm run build` compiles it
  into `dist/` with the rest of the app. The production stage doesn't need
  to copy it separately or run `prisma generate`.

## 3. Building and Pushing the Image

Run App's stacks run on Docker swarm, which needs `linux/amd64` images —
build for that platform explicitly, even on an Apple Silicon Mac:

```bash
docker buildx build --platform linux/amd64 -t <your-dockerhub-username>/task-management-api:latest --push .
```

## 4. Creating the Stack on Run App

In the Sabay Cloud+ dashboard, under **Cloud → Run App**:

1. **CREATE** a new stack and give it a name, e.g. `task-management-api`.
2. Under **Shared Env**, add:
   - `DATABASE_URL` — your Postgres connection string
   - `PORT` — `3000` (optional; the app defaults to `3000` if unset)
3. Add one service:
   - **Image**: `<your-dockerhub-username>/task-management-api:latest`
   - **Port**: `3000`
   - **Replicas**: `1`
4. Click **CREATE & DEPLOY** and wait for the stack's state to become
   **Running**.

Once running, Run App gives the service a generated `*.sabay.com` host
name you can hit immediately to confirm it's up (try `GET /tasks` and
`/api` for Swagger).

## 5. Adding a Custom Domain

1. From the stack's details, copy the **CNAME** value Run App generated
   for your service.
2. In your DNS provider, add a **CNAME** record pointing your domain (or
   subdomain) at that value, with proxying/orange-cloud **off** (DNS
   only) if your DNS provider offers it.
3. Propagation typically takes 5–30 minutes, occasionally longer.

## 6. Beginner Pitfalls

- **Building on the wrong architecture.** A plain `docker build` on an
  Apple Silicon Mac produces an `arm64` image that won't run on Run
  App's swarm — always pass `--platform linux/amd64`.
- **Forgetting to run migrations.** Deploying the image doesn't run
  `prisma migrate deploy` for you — run it once against the target
  database (from your machine, pointed at `DATABASE_URL`) before the
  app's first request.
- **Expecting a managed database.** Run App hosts your container; it
  doesn't provision Postgres for you. Point `DATABASE_URL` at a database
  you already have running and reachable.

---

Back to: [Crash Course overview](../README.md)
