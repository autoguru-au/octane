# `browserslist-config-autoguru`

## Usage

```sh
bun add --dev browserslist-config-autoguru
```

then in your `package.json` or `.browserslistrc` file:

```
extends browserslist-config-autoguru
```

### Maintenance

To keep us up to date:

1. From the root octane directory:
    1. Run `npx browserslist@latest --update-db`
1. From the browserlist-config directory:
    1. Update package.json with latest
       [browserslist](https://www.npmjs.com/package/browserslist) version
    1. Run `bun install`
    1. Run tests `bun run jest -u`

1. Add changeset using `bun changeset` and follow steps
1. Push changes and release
1. Bump consumers to use the new release (like Retail)
1. Bump versions in Retail's old-browser.js file (which configures the out of
   date banner) based on the latest jest snapshot

### Support

[browserl.ist](https://browserl.ist/?q=last%204%20chrome%20versions,%20last%204%20firefox%20versions,%20last%204%20opera%20versions,%20last%204%20edge%20versions,%20last%2010%20safari%20versions,%20last%204%20samsung%20versions,%20last%204%20and_chr%20versions,%20last%204%20and_ff%20versions,%20not%20ie%2011,%20not%20op_mini%20all,%20last%201%20year,%20not%20dead)
