# NitroBolt Docs

https://docs.nitrobolt.org/

This repository contains documentation for NitroBolt.

## Writing content

If you find a typo or have a suggestion, open an issue at https://github.com/Nitro-Bolt/docs/issues/new or submit a pull request with a fix.

Documentation pages are in the `docs` folder. Static assets and runnable extension examples are in `static`.

## Local development

The site uses a custom static site generator in the `builder` folder.

```bash
pnpm install --frozen-lockfile
# Open http://localhost:3000/
pnpm start
# Generate the production site in build/
pnpm run build-production

```
