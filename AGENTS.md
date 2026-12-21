# uikit

`@aspyn-io/uikit`: the shared React components and styles for Aspyn's web apps, in TypeScript with Tailwind and
Flowbite. A merge to `main` publishes a `0.0.0-unstable.<timestamp>` version to GitHub Packages, tagged `latest`
(`.github/workflows/publish.yml`), and the Storybook to GitHub Pages (`.github/workflows/storybook.yml`); a GitHub
release publishes its tag's version. Dependabot's merges are the exception: `github-actions` makes them with the
workflow's token, which starts no workflow, so the newest version can be older than `main`. `ui`, `recruit-portal`
and `socrates-ui` each pin a version in their lockfile and take a new one only when they bump it.

## Checks

`.github/workflows/npm.yml` runs two jobs on every pull request. Run the same commands before you push:

- `npm run lint`: ESLint. `npx eslint . --fix` fixes what it can.
- `npm run build`: `tsup`, which bundles `src/index.tsx` as ESM and CommonJS with type declarations. The job is named
  `test`, but the repository has no tests.

No pull request builds the Storybook: only a merge does. After changing a story, run `npm run build:storybook`.

## Rules here

- A component is in the package only if `src/index.tsx` exports it: it is `tsup`'s one entry (`tsup.config.ts`). A
  story puts a component in the Storybook, not in the package: `Breadcrumb` and `SubscriptionCard` have stories and
  no export.

## Testing by hand

Viewing the components in Storybook (`npm run storybook`, on port 6006), and trying a local build inside an app:
`README.md`.

## Where to look

- Running Storybook: `README.md`
- The commit and push hooks: `README.md`
- Using a local build of the package in an app: `README.md`

## Platform rules

These pages are in [aspyn-io/std](https://github.com/aspyn-io/std), not in this repository. Mission Control's agents
have a copy; on a laptop, clone it beside this one.

- Which shared library to use and how each is released: `std/platform/libraries.md`
- What a merge does, and the order for a change that spans repositories: `std/platform/path-to-production.md`
