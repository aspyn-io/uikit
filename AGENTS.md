# uikit

`@aspyn-io/uikit`: the shared React components and styles for Aspyn's web apps, in TypeScript with Tailwind and
Flowbite. A merge to `main` publishes a `0.0.0-unstable.<timestamp>` version to GitHub Packages, tagged `latest`
(`.github/workflows/publish.yml`), and the Storybook to GitHub Pages (`.github/workflows/storybook.yml`); a GitHub
release publishes its tag's version. Dependabot's merges are the exception: `github-actions` makes them with the
workflow's token, which starts no workflow, so the newest version can be older than `main`. `ui`, `recruit-portal`
and `socrates-ui` each pin a version in their lockfile and take a new one only when they bump it.

## Checks

`.github/workflows/npm.yml` runs two jobs on every pull request: `lint`, which runs the `package.json` script `lint`,
and `test`, which runs `build`. The repository has no tests.

## Rules here

None recorded yet.

## Testing by hand

Viewing the components in Storybook, and trying a local build inside an app: `README.md`.

## Where to look

- Running Storybook: `README.md`
- The commit and push hooks: `README.md`
- Using a local build of the package in an app: `README.md`

## Platform rules

- Which shared library to use and how each is released: `std/platform/libraries.md`
- What a merge does, and the order for a change that spans repositories: `std/platform/path-to-production.md`
