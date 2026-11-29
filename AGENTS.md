# AGENTS.md

Decky Loader plugin for Steam Deck: TypeScript/React frontend, Python backend, optional C backend. The README is the upstream Decky plugin-template README, not project-specific docs; trust the configs below.

## Commands

- Install deps: `pnpm i` (pnpm 9; `pnpm-lock.yaml` is lockfile v9).
- Build frontend: `pnpm run build` -> `dist/index.js` (Rollup via `@decky/rollup`).
- Rebuild on change: `pnpm run watch`.
- There is **no test/lint/typecheck script**. `pnpm test` intentionally exits 1, and `node_modules` is not committed.
- One-off source typecheck: `pnpm exec tsc --noEmit --skipLibCheck` (plain `tsc` also reports third-party declaration errors from `@decky/api`/`react-icons`).

## Layout and wiring

- `src/index.tsx` — plugin UI entrypoint. Built artifact `dist/index.js` is what Decky loads; rebuild after every frontend edit.
- `main.py` — Python backend. Exposes a `Plugin` class; async methods become callable from TS via `callable<[args], Return>("method_name")` from `@decky/api`.
- `backend/` — separate C backend template (`Makefile` -> `backend/out/hello`). This is **not** the Python backend. It is built inside Docker and is currently unused by `main.py`.
- `py_modules/` — vendored Python packages; already on the backend Python path. `decky.pyi` provides types for `import decky`; it is not a runtime module.
- `defaults/` — files copied into the root of the packaged plugin zip.
- `plugin.json` — display name (`Decky Jisho`), author, API version, flags. It currently has `_root`, so the backend runs as root; write only under `DECKY_*` paths.
- `.vscode/tasks.json` — VSCode build/deploy tasks. `.vscode/settings.json` is generated from `defsettings.json` and gitignored.

## Build/deploy quirks

- Full plugin packaging uses Decky CLI at `cli/decky`: `.vscode/setup.sh` installs prerequisites, `.vscode/build.sh` runs `sudo -E cli/decky plugin build $(pwd)` and outputs a zip to `out/`.
- The only CI workflow (`.github/workflows/main.yml`) is manual (`workflow_dispatch`). It runs the same CLI build and uploads `out/Decky Jisho.zip`; it does not run tests or typechecks.
- Renaming the plugin requires keeping the name in sync across `plugin.json`, `.vscode/settings.json` (`pluginname`), and the CI artifact path `out/Decky Jisho.zip`.
- Do not commit generated output: `dist/`, `backend/out/`, `out/`, `cli/`, `node_modules/`, `.vscode/settings.json`.

## Frontend conventions

- JSX uses the automatic runtime (`"jsx": "react-jsx"` in `tsconfig.json`). Keep using `@decky/ui` components.
- React/ReactDOM are peer deps supplied by the loader; pnpm is configured to ignore missing peers.
- `src/index.tsx` still contains template UI strings (timer demo); update them if the plugin naming is relevant to the task.

## Dev environment

- `flake.nix`/`.envrc` provide a Nix devShell with Node, pnpm, and jq; `.direnv/` is ignored.
- Upstream template source: `SteamDeckHomebrew/decky-plugin-template`. Keep `package.json`, `tsconfig.json`, and `.vscode/` scripts roughly in sync with it.
