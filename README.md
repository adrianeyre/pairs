# Pairs Game

[![CI](https://github.com/adrianeyre/pairs/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/adrianeyre/pairs/actions/workflows/ci.yml?query=branch%3Amaster)
[![Coverage](https://codecov.io/gh/adrianeyre/pairs/graph/badge.svg?branch=master)](https://codecov.io/gh/adrianeyre/pairs)
[![Release](https://github.com/adrianeyre/pairs/actions/workflows/release.yml/badge.svg?branch=master)](https://github.com/adrianeyre/pairs/actions/workflows/release.yml)
[![Website](https://img.shields.io/website?url=https%3A%2F%2Fpairs.adrianeyre.co.uk&label=pages)](https://pairs.adrianeyre.co.uk/)
[![Latest release](https://img.shields.io/github/v/release/adrianeyre/pairs?sort=semver)](https://github.com/adrianeyre/pairs/releases/latest)
[![Node](https://img.shields.io/badge/node-%3E%3D26-339933?logo=node.js&logoColor=white)](package.json)
[![pnpm](https://img.shields.io/badge/pnpm-%3E%3D12-F69220?logo=pnpm&logoColor=white)](package.json)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-FE5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org)
[![semantic-release](https://img.shields.io/badge/semantic--release-conventionalcommits-e10079?logo=semantic-release)](https://github.com/semantic-release/semantic-release)

#### Technologies: TypeScript, Vite

A remake of the classic game Pairs

## Index

- [Installation and Run](#Install)
- [Development](#Development)
- [Releases](#Releases)
- [Screen Shots](#Shots)
- [Play Pairs](#Play)

## <a name="Install">Installation and Run</a>

Node 26 or newer and pnpm 12 or newer are required (see `devEngines` in
`package.json`).

```shell
$ git clone https://github.com/adrianeyre/pairs
$ cd pairs
$ pnpm install
$ pnpm start
```

`pnpm start` runs the Vite dev server and prints a local URL to open — the old
step of opening `public/index.html` by hand is gone, along with the browserify
bundle it used to load.

## <a name="Development">Development</a>

| Command                   | What it does                                        |
| ------------------------- | --------------------------------------------------- |
| `pnpm start` / `pnpm dev` | Dev server with hot reload                          |
| `pnpm build`              | Typecheck, then build the production site to `dist` |
| `pnpm preview`            | Serve the built site from `dist`                    |
| `pnpm typecheck`          | `tsc --noEmit` (TypeScript 7)                       |
| `pnpm lint`               | ESLint (`--fix` variant: `pnpm lint:fix`)           |
| `pnpm format`             | Prettier write (`format:check` to verify only)      |
| `pnpm test`               | Vitest, once (`test:watch`, `test:coverage`)        |

CI runs on every pull request against `master` and on every push to `master`.
Formatting, lint, typecheck, tests (with coverage, sent to
[Codecov](https://codecov.io/gh/adrianeyre/pairs)) and the build each run as a
job of their own, side by side, and the `CI passed` job sums them up as the one
check to require.

## <a name="Releases">Releases</a>

Commits follow [Conventional Commits](https://www.conventionalcommits.org).
When CI passes on a push to `master`, the Release workflow starts: in parallel,
semantic-release works out the next version from the commit messages, bumps
`package.json`, writes `CHANGELOG.md`, tags the commit and publishes a GitHub
release, while the site is built from the same commit. Once both are done, the
site is deployed to GitHub Pages. CI is not run a second time for the release.

## <a name="Shots">Screen Shots</a>

[![Screenshot](https://raw.githubusercontent.com/adrianeyre/pairs/master/images/screenshot1.png)](https://raw.githubusercontent.com/adrianeyre/pairs/master/images/screenshot1.png 'Game View')

[![Screenshot](https://raw.githubusercontent.com/adrianeyre/pairs/master/images/screenshot2.png)](https://raw.githubusercontent.com/adrianeyre/pairs/master/images/screenshot2.png 'Game View')

## <a name="Play">Play Pairs</a>

- [Play Pairs](https://pairs.adrianeyre.co.uk/)
