# Astro v6 Beta + Wrangler `main` Repro

Minimal repro showing that `wrangler deploy` fails when `main` is set to the Astro v6 beta guide value, and succeeds when set to Astro's built worker output.

## Environment

- `node -v`: `v24.13.0`
- `pnpm -v`: `10.18.3`
- `wrangler -v`: `4.65.0`

Pinned package versions:

- `astro@6.0.0-beta.11`
- `@astrojs/cloudflare@13.0.0-beta.7`
- `wrangler@4.65.0`

## Repro Commands

Run from repo root:

```bash
pnpm install --no-frozen-lockfile
pnpm repro:fail > logs/fail.txt 2>&1
pnpm repro:pass > logs/pass.txt 2>&1
```

Scripts:

- `pnpm repro:fail` -> `pnpm build && wrangler deploy --config wrangler.fail.jsonc --dry-run`
- `pnpm repro:pass` -> `pnpm build && wrangler deploy --config wrangler.pass.jsonc --dry-run`

## Failing vs Passing `main`

| Case | `main` value | Result |
| :--- | :--- | :--- |
| Failing config (`wrangler.fail.jsonc`) | `@astrojs/cloudflare/entrypoints/server` | Fails with missing entrypoint |
| Passing config (`wrangler.pass.jsonc`) | `./dist/_worker.js/entry.mjs` | Succeeds in `--dry-run` |

## Expected vs Actual

Expected:

1. `repro:fail` should fail with entrypoint not found.
2. `repro:pass` should succeed in dry-run and print upload + bindings.

Actual:

1. `repro:fail` fails with:
   - `The entry-point file at "@astrojs/cloudflare/entrypoints/server" was not found.`
2. `repro:pass` succeeds and prints:
   - `Total Upload: ...`
   - `Your Worker has access to the following bindings:`
   - `env.ASSETS`
   - `--dry-run: exiting now.`

Full output is captured in:

- `logs/fail.txt`
- `logs/pass.txt`
