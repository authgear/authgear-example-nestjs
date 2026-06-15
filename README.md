# NestJS + Authgear Example

This example demonstrates how to protect a [NestJS](https://nestjs.com/) API with [Authgear](https://www.authgear.com/) using the [`@authgear/nestjs`](https://www.npmjs.com/package/@authgear/nestjs) SDK. It verifies Authgear-issued JWT access tokens on incoming requests and exposes the verified claims to your controllers.

## What's inside

- A global authentication guard that requires a valid Authgear bearer token on every route
- A public route (`/health`) opted out of authentication with `@Public()`
- A protected route (`/me`) that returns the verified token claims via `@CurrentUser()`
- A small zero-build browser frontend that logs in with Authgear and calls the protected route

## Routes

| Method | Path      | Auth      | Description                            |
| ------ | --------- | --------- | -------------------------------------- |
| GET    | `/health` | Public    | Health check (`@Public()`, no token)   |
| GET    | `/me`     | Protected | Returns claims from the verified token |

The guard is registered globally (`global: true`), so every route requires a valid bearer token except those marked `@Public()`.

## Prerequisites

- An [Authgear](https://portal.authgear.com/) account with a project created
- Node.js 22+
- In the Authgear Portal, an application with **Issue JWT as access token** enabled. For the browser frontend below, use a **Single Page Application** client and register `http://localhost:8080/` as a Redirect URI (exact match, including the trailing slash).

## Getting started

### 1. Install dependencies

```bash
npm install
```

### 2. Set up environment variables

```bash
cp .env.example .env
```

Edit `.env` and set:

- `AUTHGEAR_ENDPOINT` — your Authgear project endpoint (required)
- `AUTHGEAR_CLIENT_ID` — optional; if set, the token's `client_id` claim is also asserted

### 3. Run the API

```bash
npm run start:dev
```

The app listens on http://localhost:3000.

## Try it

Public route — works without a token:

```bash
curl -i http://localhost:3000/health
# 200 {"status":"ok"}
```

Protected route — rejected without a token:

```bash
curl -i http://localhost:3000/me
# 401 Unauthorized
```

Protected route — with a valid Authgear access token (JWT):

```bash
curl -i http://localhost:3000/me \
  -H "Authorization: Bearer <YOUR_AUTHGEAR_ACCESS_TOKEN>"
# 200 {"sub":"...","isVerified":true,...}
```

The token must be a **JWT access token**, which requires "Issue JWT as access token" to be enabled for the application in the Authgear portal. The easiest way to obtain one is the browser login page below.

## Browser login (`frontend/`)

`frontend/index.html` is a zero-build static page that logs in with the [Authgear Web SDK](https://www.npmjs.com/package/@authgear/web) (loaded from a CDN) and calls the protected `/me` route with the access token — the realistic end-to-end flow. CORS is enabled in the API so the browser can call it.

1. In the Authgear portal, use a **Single Page Application** client and:
   - add `http://localhost:8080/` as a **Redirect URI** (exact match, including the trailing slash);
   - enable **Issue JWT as access token**.
2. Edit `frontend/index.html` and set `ENDPOINT` and `CLIENT_ID` to your project.
3. Serve it (any static server works):

   ```bash
   cd frontend
   python3 -m http.server 8080
   ```

4. Open http://localhost:8080, click **Log in**, then **Call /me** — you should see `200` with the verified token claims. **Call /health** works without logging in.

## Learn more

- [`@authgear/nestjs` on npm](https://www.npmjs.com/package/@authgear/nestjs)
- [SDK documentation](https://authgear.github.io/authgear-sdk-nestjs/)
- [Authgear documentation](https://docs.authgear.com/)

## License

Apache-2.0. See [LICENSE](./LICENSE).
