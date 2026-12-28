# Octane

[![Styled with Prettier](https://img.shields.io/badge/styled%20with-prettier-ff69b4.svg?style=flat-square)](https://github.com/prettier/prettier)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)

> A collection of packages for TypeScript/JavaScript projects at [AutoGuru](https://www.autoguru.com.au/).

## Packages

| Package | Description | Version |
| ------- | ----------- | ------- |
{{#each packages}}
| [`{{{this.name}}}`]({{{this.folder}}}) | {{{this.description}}} | [![npm version](https://img.shields.io/npm/v/{{{this.name}}}.svg?style=flat-square)](https://npmjs.org/package/{{{this.name}}}) |
{{/each}}

## Development

This is a [Bun](https://bun.sh/) workspace monorepo. [Nx](https://nx.dev/) runs the builds and [Changesets](https://github.com/changesets/changesets) handles versions and releases. The Bun and Node versions to use are in `package.json`, under `packageManager` and `volta`.

| Command | What it does |
| ------- | ------------ |
| `bun install` | Installs dependencies |
| `bun run build:all` | Builds every package |
| `bun run test` | Runs the tests |
| `bun run lint` | Lints the packages and fixes what it can |
| `bun run format` | Formats the repo with Prettier |
| `bun run generate` | Regenerates this readme from `templates/root_readme.hbs.md` |

## Releasing

1. Run `bun run changeset` in your branch and commit the file it creates.
2. Once your PR merges, a "Version Packages" PR is opened or updated with the new versions and changelogs.
3. Merging that PR publishes the packages to npm and creates the GitHub releases.

## Claude

Mention `@claude` in an issue, a PR comment or a review to ask Claude for help. The Claude Code Review workflow is started by hand from the Actions tab.

## License

MIT &copy; [AutoGuru](https://www.autoguru.com.au/)

<a href="http://www.autoguru.com.au/"><img src="https://cdn.autoguru.com.au/images/logos/autoguru.svg" alt="AutoGuru" width="150" /></a>
