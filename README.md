# CI/CD Lab

A small Express and TypeScript app with a working CI/CD pipeline. Pull requests are verified by GitHub Actions, and the app is deployed to Render.

## Requirements

- Node.js 24 (see `.nvmrc`) and npm
- Git

## Get started

```bash
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). The [health endpoint](http://localhost:3000/api/health) returns HTTP 200 with:

```json
{"status":"ok"}
```

Stop the server with Ctrl+C.

## Scripts

- `npm run dev`: start the development server with automatic restarts.
- `npm run typecheck`: type-check the app and the tests without generating output.
- `npm test`: run every `test/**/*.test.ts` file. Tests start and stop their own server.
- `npm run build`: compile the app into `dist`.
- `npm start`: run the compiled app after building it.
- `npm run audit:deps`: fail on high or critical vulnerabilities in production dependencies.
- `npm run verify`: run all of the checks above. This is the same command CI runs.

## Continuous integration

`.github/workflows/ci.yml` runs `npm ci` and `npm run verify` on every pull request to `main` and on every push to `main`. Run `npm run verify` locally before opening a pull request.

## Configuration

| Variable      | Default       | Purpose                              |
| ------------- | ------------- | ------------------------------------ |
| `PORT`        | `3000`        | Port the server listens on.          |
| `APP_VERSION` | `development` | Version shown on the home page.      |

Neither variable is required to run the app locally.
