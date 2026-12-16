# rengarenk-dizayn-cicekleri

Vite + React + TypeScript SPA with [shadcn-ui](https://ui.shadcn.com) and Tailwind CSS, backed by a hosted [Supabase](https://supabase.com) project. The production bundle is served by nginx inside Docker; there is no backend process of this repo's own to run locally.

## Tech stack

- Vite, React 19, TypeScript
- shadcn-ui, Tailwind CSS
- @tanstack/react-query, react-hook-form, zod, recharts, sonner, lucide-react
- Supabase JS client (hosted project — URL/anon key are client-safe by Supabase's own design; see docs/TECHNICAL_DEBT.md item 5)

## Local development (Docker-first)

Everything builds, tests, and runs in containers per this repo's workflow:

```sh
# 1. Clone
git clone https://github.com/RasimAghayev/rengarenk-dizayn-cicekleri.git
cd rengarenk-dizayn-cicekleri

# 2. Gate: test stage (vitest suite + tsc type-check + vite build)
#    then the runtime image build.
make verify

# 3. Start the stack (runs verify first)
make up
# app: http://localhost:20070/  (health: /healthz)
```

- `make test` — Docker `test` stage: the vitest suite (`npm run test`) plus the TypeScript project-reference type-check (`npx tsc -b`). A failure here can be a failing test or a type error.
- `make build` — runtime image (`docker compose build app`); structurally re-runs the `test` stage, so no runtime image exists whose tests didn't pass.
- `make lint` — `npm run lint` inside the test-stage image (non-blocking; surfaces pre-existing ESLint findings, see docs/TECHNICAL_DEBT.md item 23).
- `make down` / `make logs` / `make shell` — stop the stack, follow logs, open a shell in the runtime image.
- `make clean` — removes local build output; containers/images only with `CONFIRM=1` (never deletes user data).

Environment: copy `.env.example` to `.env` and fill in placeholders. `src/integrations/supabase/client.ts` reads `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY` from the environment and throws at startup if either is missing. No real values in `.env.example` ever.

## CI status

- `.github/workflows/ci.yml` runs the Docker `test` stage and the runtime build on pushes and pull requests to `main`, `test` and `preview`.
- TypeScript is pinned to `~6.0.3`: typescript-eslint 8.x supports only `typescript >=4.8.4 <6.1.0`, and TypeScript 7 made `npm ci` fail with ERESOLVE. Dependabot ignores TypeScript 6.1+ until typescript-eslint supports it.

## How to contribute

See [CONTRIBUTING.md](CONTRIBUTING.md). Branches: `<type>/<issue>-<slug>`, cut from `test`. Conventional commits. No AI attribution in commits or PRs (no `Co-Authored-By` / `Claude-Session` trailers).

## Deploy

Publish via Lovable (Project > Settings > Domains > Connect Domain) or push to `main` — the CI pipeline publishes only on tags (no registry credentials configured yet).
