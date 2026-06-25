# Ruma docs site

Public product + Partner API documentation, built with [Mintlify](https://mintlify.com).
Target: **https://docs.rumacare.com**

## Contents

- `docs.json` — site config (theme, nav, OpenAPI source)
- `index.mdx`, `getting-started.mdx`, `guides/` — written guides (MDX)
- `api-reference/openapi-v1.yaml` — Partner API spec; Mintlify auto-generates the
  reference pages from it. Keep it in sync with the platform's
  `public/api-docs/openapi-v1.yaml`.

## Local preview

```bash
npm i -g mint
cd docs-site
mint dev          # http://localhost:3000
```

## Going live (one-time, requires account + DNS access)

This folder is the docs source. To avoid granting Mintlify's GitHub app access to
the PHI monorepo, **publish it from a standalone public repo** (e.g.
`rumacare/docs`) rather than connecting Mintlify to this repository.

1. Create the public repo and push the contents of `docs-site/` to its root.
2. In the Mintlify dashboard, connect that repo.
3. Add the custom domain `docs.rumacare.com` and create the CNAME record Mintlify
   provides at the DNS provider.
4. Link the site from the app nav (point an in-app "Docs" link at
   `https://docs.rumacare.com`).

## Updating

Edit the MDX files and push — Mintlify rebuilds on commit. When the platform's
OpenAPI spec changes, copy it over the local `api-reference/openapi-v1.yaml`.
