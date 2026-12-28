# Octane

[![Styled with Prettier](https://img.shields.io/badge/styled%20with-prettier-ff69b4.svg?style=flat-square)](https://github.com/prettier/prettier)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)

> A collection of packages for TypeScript/JavaScript projects at
> [AutoGuru](https://www.autoguru.com.au/).

## Packages

| Package                                                        | Description                                                    | Version                                                                                                                                                   |
| -------------------------------------------------------------- | -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`@autoguru/babel-preset`](packages/babel-preset)              | AutoGuru's org-wide Babel preset                               | [![npm version](https://img.shields.io/npm/v/@autoguru/babel-preset.svg?style=flat-square)](https://npmjs.org/package/@autoguru/babel-preset)             |
| [`@autoguru/eslint-plugin`](packages/eslint-plugin)            | AutoGuru's shareable eslint config and custom plugins          | [![npm version](https://img.shields.io/npm/v/@autoguru/eslint-plugin.svg?style=flat-square)](https://npmjs.org/package/@autoguru/eslint-plugin)           |
| [`@autoguru/jest-preset`](packages/jest-preset)                | AutoGuru's generic Jest preset                                 | [![npm version](https://img.shields.io/npm/v/@autoguru/jest-preset.svg?style=flat-square)](https://npmjs.org/package/@autoguru/jest-preset)               |
| [`@autoguru/tsconfig`](packages/tsconfig)                      | AutoGuru's TypeScript shared config                            | [![npm version](https://img.shields.io/npm/v/@autoguru/tsconfig.svg?style=flat-square)](https://npmjs.org/package/@autoguru/tsconfig)                     |
| [`@autoguru/utilities`](packages/utilities)                    | A collection of smallish things that help AutoGuru write code. | [![npm version](https://img.shields.io/npm/v/@autoguru/utilities.svg?style=flat-square)](https://npmjs.org/package/@autoguru/utilities)                   |
| [`browserslist-config-autoguru`](packages/browserslist-config) | AutoGuru's org-wide browserslist config                        | [![npm version](https://img.shields.io/npm/v/browserslist-config-autoguru.svg?style=flat-square)](https://npmjs.org/package/browserslist-config-autoguru) |
| [`create-guru`](packages/create-guru)                          | Create a GDU project                                           | [![npm version](https://img.shields.io/npm/v/create-guru.svg?style=flat-square)](https://npmjs.org/package/create-guru)                                   |
| [`gdu`](packages/gdu)                                          | AutoGuru's development toolkit                                 | [![npm version](https://img.shields.io/npm/v/gdu.svg?style=flat-square)](https://npmjs.org/package/gdu)                                                   |
| [`renovate-config-autoguru`](packages/renovate-config)         | AutoGuru's org-wide Renovate config                            | [![npm version](https://img.shields.io/npm/v/renovate-config-autoguru.svg?style=flat-square)](https://npmjs.org/package/renovate-config-autoguru)         |

## Development

This is a [Bun](https://bun.sh/) workspace monorepo. [Nx](https://nx.dev/) runs
the builds and [Changesets](https://github.com/changesets/changesets) handles
versions and releases. The Bun and Node versions to use are in `package.json`,
under `packageManager` and `volta`.

| Command             | What it does                                                |
| ------------------- | ----------------------------------------------------------- |
| `bun install`       | Installs dependencies                                       |
| `bun run build:all` | Builds every package                                        |
| `bun run test`      | Runs the tests                                              |
| `bun run lint`      | Lints the packages and fixes what it can                    |
| `bun run format`    | Formats the repo with Prettier                              |
| `bun run generate`  | Regenerates this readme from `templates/root_readme.hbs.md` |

## Releasing

1. Run `bun run changeset` in your branch and commit the file it creates.
2. Once your PR merges, a "Version Packages" PR is opened or updated with the
   new versions and changelogs.
3. Merging that PR publishes the packages to npm and creates the GitHub
   releases.

## Claude

Mention `@claude` in an issue, a PR comment or a review to ask Claude for help.
The Claude Code Review workflow is started by hand from the Actions tab.

## License

MIT &copy; [AutoGuru](https://www.autoguru.com.au/)

<a href="http://www.autoguru.com.au/"><img src="https://cdn.autoguru.com.au/images/logos/autoguru.svg" alt="AutoGuru" width="150" /></a>
