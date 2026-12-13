# SvelteKit Template

[Get Started](#get-started) · [Included Stack](#included-stack) · [Repository Layout](#repository-layout) · [Verification](#verification) · [App Guide][app-readme] · [Agent Instructions][agents]

An opinionated SvelteKit starter for AI-driven development. It scaffolds a non-interactive application with UI components, database, authentication, i18n, and agent tooling preconfigured.

## Get Started

Requires Node 22.17 or newer, `pnpm`, `curl`, and `tar` for setup, plus `podman` for the generated app's local PostgreSQL database.

Create a new app in `my-app` (the target directory must be new or empty):

```bash
curl -fsSL https://raw.githubusercontent.com/kaufmann-dev/sveltekit-template/main/create.sh | bash -s -- my-app
```

- `create.sh` runs without prompts using the latest `sv` and `shadcn-svelte` releases, failing fast if a new CLI version introduces an unhandled prompt.
- Set `VERBOSE=1` to stream setup output instead of buffering it until an error occurs:

```bash
curl -fsSL https://raw.githubusercontent.com/kaufmann-dev/sveltekit-template/main/create.sh | VERBOSE=1 bash -s -- my-app
```

- Test a local template checkout by setting `SVELTEKIT_TEMPLATE_DIR` to this directory and targeting a path outside it:

```bash
SVELTEKIT_TEMPLATE_DIR="$PWD" bash create.sh ../my-app
```

For commands, database setup, and usage inside a generated app, see the [App Guide][app-readme].

## Included Stack

| Category             | Tools                                                     |
| -------------------- | --------------------------------------------------------- |
| Framework            | SvelteKit, @sveltejs/adapter-node                         |
| UI & Styling         | Tailwind CSS, shadcn-svelte, @lucide/svelte, mode-watcher |
| Data & Auth          | PostgreSQL, Drizzle ORM, Better Auth                      |
| Forms & Validation   | SvelteKit remote functions, Zod                           |
| Email                | Resend, better-svelte-email                               |
| Internationalisation | Paraglide                                                 |
| Testing & Quality    | Vitest, svelte-check, ESLint, Prettier                    |
| Local Development    | Vite, pnpm, Podman                                        |

- `shadcn-svelte` uses the `b27GcrTs` preset (`rhea`, `neutral`, Lucide icons, Inter, `0.45rem` radius, subtle menu accent).
- The `form` component is omitted because forms use SvelteKit remote functions with `field` components instead of Superforms/formsnap.
- Preinstalled `src/lib/components/ui/**` components disable type-checked ESLint rules while remaining type-checked by `svelte-check`.

## Repository Layout

| Path                             | Purpose                                                   |
| -------------------------------- | --------------------------------------------------------- |
| `create.sh`                      | Non-interactive installer                                 |
| `template/README.md`             | Development guide copied to generated apps as `README.md` |
| `template/AGENTS.md`             | App-development instructions copied to generated apps     |
| `scripts/verify-scaffold.sh`     | End-to-end scaffold verification script                   |
| `.github/workflows/scaffold.yml` | Automated verification workflow                           |
| `AGENTS.md`                      | Maintainer instructions for this template repository      |

`create.sh` copies `template/README.md` and `template/AGENTS.md` into the generated app and removes `create.sh`, `template/`, `scripts/verify-scaffold.sh`, and `.github/workflows/scaffold.yml`.

## Verification

Run the full scaffold check from this checkout:

```bash
bash scripts/verify-scaffold.sh
```

GitHub Actions runs the same script on pushes, pull requests, daily at 06:23 UTC, and manual dispatch.

[app-readme]: template/README.md
[agents]: AGENTS.md
