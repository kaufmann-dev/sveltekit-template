# Repository Instructions

Instructions for maintaining `sveltekit-template`. Generated applications receive `template/AGENTS.md` instead of this file.

## Verification

Run the full scaffold check in a temporary directory after changing `create.sh`, `template/`, or repository configuration:

```bash
bash scripts/verify-scaffold.sh
```

To inspect a local scaffold manually without deleting it, target a directory outside this checkout:

```bash
SVELTEKIT_TEMPLATE_DIR="$PWD" bash create.sh ../my-app
```

`scripts/verify-scaffold.sh` verifies:

- `src/lib/server/db/auth.schema.ts` and a non-empty `drizzle/*.sql` migration exist.
- Template-only files (`template/`, `scripts/verify-scaffold.sh`, `.github/workflows/scaffold.yml`, `INSTRUCTIONS.md`) are absent from the generated app.
- Generated `README.md` and `AGENTS.md` match `template/README.md` and `template/AGENTS.md` after Prettier formatting.
- `pnpm build`, `pnpm check`, `pnpm lint`, and `pnpm exec vitest run` succeed, with no browser test packages installed.
- The production Node server responds `200` on `/` and `404` on an unknown route.

## Template Packaging

- `create.sh` runs `exec </dev/null` and `pnpm --config.minimumReleaseAge=0 dlx` for `sv@latest` and `shadcn-svelte@latest`. Pass explicit CLI flags for any new interactive prompts so setup never hangs or exits with a partial install.
- `create.sh` sets `pnpm_config_frozen_lockfile=false` for `sv create` only. `sv` changes `package.json` after pnpm has written the lockfile, and pnpm's frozen-lockfile default in CI would fail the install.
- `create.sh` overwrites the generated app's `README.md` and `AGENTS.md` from `template/` and deletes `create.sh`, `template/`, `scripts/verify-scaffold.sh`, and `.github/workflows/scaffold.yml`. Put generated-app documentation in `template/README.md` and `template/AGENTS.md`, and template-repository documentation in the repo root.
- `create.sh` patches `eslint.config.js` in generated apps to disable type-checked rules on `src/lib/components/ui/**`, disable `svelte/no-navigation-without-resolve` on `button.svelte`, and ignore `_payload` in `chart-tooltip.svelte`.
