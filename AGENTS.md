# uikit

`@aspyn-io/uikit`: the shared React components and styles for Aspyn's web apps, in TypeScript with Tailwind and
Flowbite. Every merge to `main` publishes a new version to GitHub Packages and the Storybook to GitHub Pages; an app
takes the new version by bumping its dependency.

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
