
# Auth Service

SSO provider for the LifeSync Games platform, built with [NestJS](https://github.com/nestjs/nest) + MongoDB. Handles user registration/login via Firebase, issues the JWTs every other LSG service validates, manages roles, and brokers OAuth (GitLab, GitHub) so Vitrina can verify repository ownership.

- **Port:** 3000
- **Main routes:** `/auth` (register, login, profile), `/oauth` (GitLab/GitHub authorize, callback, connections), `/users` (roles), `/internal/*` (API-key protected, for other LSG services)

## Requirements

- Node.js (v20 or higher recommended)
- npm (v10 or higher recommended)

## Project Setup

### Install Dependencies

```bash
npm install
```

### Environment

Copy `.env.example` to `.env` and fill in:

- `PORT`, `MONGODB_URI`, `JWT_SECRET`
- `VITRINA_API_KEY` — validates the `x-api-key` header on `/internal/*`
- `CORS_ORIGINS` — comma-separated allowed origins
- `GITLAB_CLIENT_ID` / `GITLAB_CLIENT_SECRET` / `GITLAB_CALLBACK_URL`
- `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` / `GITHUB_CALLBACK_URL`
- Firebase Admin SDK credentials (see below)

### Firebase Configuration

Firebase Admin SDK credentials are read from environment variables, not a service account file.

1. From your Firebase Console, get the service account credentials and set:
   - `FIREBASE_PROJECT_ID`
   - `FIREBASE_CLIENT_EMAIL`
   - `FIREBASE_PRIVATE_KEY`
2. **Important:** Keep the `\n` escape sequences literal in `FIREBASE_PRIVATE_KEY` (single line); the app restores real newlines at runtime.
3. **Never commit `.env` to version control.** It contains sensitive credentials.


## Compile and Run the Project

```bash
# Development
npm run start

# Watch mode
npm run start:dev

# Production mode
npm run start:prod
```

## Run Tests

```bash
# Unit tests
npm run test

# End-to-end (e2e) tests
npm run test:e2e

# Test coverage
npm run test:cov
```