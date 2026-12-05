# VTuberKitForYMM4 Manual

The user manual and update metadata for VTuberKitForYMM4, built with
[Astro Starlight](https://starlight.astro.build) and published to
<https://vtuberkitforymm4.takoyakisoft.com> by Cloudflare Pages on every push to `main`.

## Pages

Pages live in `src/content/docs/`; images live in `public/images/`.

| Command        | Action                                       |
| :------------- | :------------------------------------------- |
| `pnpm install` | Install dependencies                         |
| `pnpm dev`     | Start the local dev server at `localhost:4321` |
| `pnpm build`   | Build the site to `./dist/`                  |

## Update metadata

The plugins check for updates at startup by reading a small JSON document:

| Plugin line | File                          | URL                       |
| :---------- | :---------------------------- | :------------------------ |
| V1 (1.x)    | `public/update/latest.json`   | `/update/latest.json`     |
| V2 (2.x)    | `public/update/v2/latest.json` | `/update/v2/latest.json` |

V1 and V2 install side by side, so each file announces only its own line's releases.
Both point to the same BOOTH page. Shipped V1 builds read `/update/latest.json`, so that
path must stay the V1 file.

Do not edit these files by hand. A version tag in the plugin repository sends the
version to `.github/workflows/publish-plugin-version.yml`, which picks the file from the
major version, rewrites it and pushes to `main`. A version with any other major version
fails the workflow. `public/_headers` serves both files uncached.
