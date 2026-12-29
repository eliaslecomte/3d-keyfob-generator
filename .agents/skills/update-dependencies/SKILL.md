---
name: update-dependencies
description: Update the tooling and package dependencies of this repository, with its check commands, landing rule and known blocked updates. Use when asked to update, bump or audit dependencies here, or when a dependency update is blocked.
---

# Update dependencies

<!-- workflow: example=update-dependencies version=2026-12-29 -->

Vite and React Three Fiber app managed with npm. There is no test suite.

## System tooling updates

No runtime is pinned. Use the current Node LTS release and do not add a version file just for an update.

## Package updates

1. Find outdated packages: `npx npm-check-updates`.
2. Keep caret ranges.
3. Update patches and minors together. Take majors one at a time, after reading the migration guide.
4. Install with `npm install`, then verify:

   ```bash
   npm ci
   npm run build
   ```

5. Move `react`, `react-dom`, `@react-three/fiber` and `@react-three/drei` together.
6. For a change to React, three or either `@react-three` package, run `npm run preview` as a background
   process and check in a browser that the canvas renders and that both keyfob variants export an STL.
7. Never use `--force` or `--legacy-peer-deps`. When peers block an update, take the newest
   compatible release on the current line and record the blocker below.

## Landing

`netlify.toml` is present, so treat `main` as a production branch and open a pull request, unless you
confirm that no site is connected.

Commit as `chore(deps): ...`. Look for an open dependency pull request first and reuse it when it fits.

## Known caveats and blocked updates

Recheck every entry on each run. Remove it once the blocker is gone, and add new ones in the same change as
`- <package> <version>: blocked by <reason> (evidence, date); recheck when <condition>.`

- `three` no longer publishes `examples/fonts`. The font is vendored in
  `src/assets/helvetiker_bold.typeface.json`; keep importing it from there.
- The build warns about a chunk above 500 kB. That is expected.
