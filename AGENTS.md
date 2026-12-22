# uikit

`@aspyn-io/uikit`: the shared React components and styles for Aspyn's web apps, in TypeScript with Tailwind and
Flowbite. A push to `main` publishes a `0.0.0-unstable.<timestamp>` version to GitHub Packages and deploys
Storybook to GitHub Pages. A published GitHub release uses the version from its tag. The
[publish workflow](.github/workflows/publish.yml) publishes with `unstable` and then updates `latest`.
Dependabot merges made with `GITHUB_TOKEN` do not trigger the push workflows, so the newest package can be
older than `main`. `ui`, `recruit-portal` and `socrates-ui` each pin a version in their lockfile and take a new
one only when they bump it.

## Checks

CI reference, not a local checklist. On pull requests targeting `main`, the
[npm workflow](.github/workflows/npm.yml) runs `npm ci` in each job, then:

- `npm run lint`: ESLint.
- `npm run build --if-present`: `tsup` bundles `src/index.tsx` as ESM and CommonJS with type declarations. The job is named
  `test`, but the repository has no tests.

`main` requires the `lint` and `test` checks by job name. Renaming either job blocks every pull request until the
branch rule names the new check, so change both together.

The [Storybook workflow](.github/workflows/storybook.yml) runs on pushes to `main` or manual dispatch, not PRs.
For local checks, start with [Validate a change locally](README.md#validate-a-change-locally).

## Rules here

- A component is in the package only if `src/index.tsx` exports it: it is `tsup`'s one entry (`tsup.config.ts`). A
  story puts a component in the Storybook, not in the package: `Breadcrumb` and `SubscriptionCard` have stories and
  no export.
- Don't export `Breadcrumb` or `SubscriptionCard`, or build on them, without asking. No app uses either: `ui` has its
  own `Breadcrumb` (`src/components/Breadcrumb.tsx`, with `ui`'s `Link`), and customer-portal, which doesn't use this
  package, has its own `SubscriptionCard`.

## Testing by hand

Open the affected story in [local Storybook](README.md#running-the-storybook). To verify package exports or
consumer behavior, [try a local build in an app](README.md#local-package-development); a working story does not
verify that the component is exported.

## Where to look

- Running Storybook: `README.md`
- The commit and push hooks: `README.md`
- Using a local build of the package in an app: `README.md`

## Platform rules

These pages are in [aspyn-io/std](https://github.com/aspyn-io/std), not in this repository. Mission Control's agents
have a copy; on a laptop, clone it beside this one.

- Which shared library to use and how each is released: `std/platform/libraries.md`
- What a merge does, and the order for a change that spans repositories: `std/platform/path-to-production.md`
