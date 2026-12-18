# Contributing to Leaflet.Polydraw

Bug reports, documentation fixes, and code contributions are welcome. For a
larger feature or a public API change, open an issue first so we can agree on
the scope. Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).

For bugs, include the Polydraw and Leaflet versions, browser and OS, input
method (mouse, touch, stylus, or keyboard), and steps to reproduce. A small
example or sample GeoJSON helps with geometry issues. Report vulnerabilities
privately as described in the [Security Policy](SECURITY.md).

## Local checks

Use Node.js 18 or newer and npm 9 or newer. From the repository root:

```sh
cd Leaflet.Polydraw
npm ci
npm run lint
npm run test:types
npm test -- --run
```

For changes that affect Leaflet compatibility, run `npm run test:leaflet:matrix`
from the same directory. It changes the locally installed Leaflet version
without changing the lockfiles.

For changes to browser interactions, add or update a Playwright regression test
where practical. From `Leaflet.Polydraw`, run:

```sh
npm --prefix demo ci --ignore-scripts
npx playwright install
npm run test:playwright
```

Open a focused PR against `main`. Describe the change and how you tested it,
and update the relevant [docs](docs/) if user-facing behavior changes.
