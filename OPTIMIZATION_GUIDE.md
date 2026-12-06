# Build and maintenance guide

## Pipeline

`kanilros/kanilros` on Forgejo is the authoritative source repository, with a one-way push mirror (`main`-only) to GitHub (`hrafnkellbrimar/kanilros`).
- **Forgejo Actions (`.forgejo/workflows/ci.yml`):** runs `make check` on pull requests and pushes using Bluefin's `bluefin-ruby` runner (`ruby:4.0-bookworm`).
- **GitHub Actions (`.github/workflows/build-and-deploy.yml`):** runs on mirrored pushes to `main`, manual dispatches, and a weekly `bundle-audit` schedule, deploying `docs/_site` to GitHub Pages.

Every run:

1. Installs the Ruby version from `.ruby-version` and the locked gems.
2. Builds Jekyll with production settings and strict front matter.
3. Validates metadata, image alternatives, and JSON-LD entities.
4. Validates generated HTML and internal links with HTMLProofer.
5. Audits locked gems against the Ruby advisory database.

Only a push to `main` uploads and deploys the Pages artifact. The deploy job receives `pages: write` and `id-token: write`; other jobs retain read-only repository access.

## Dependency policy

- `Gemfile.lock` makes local and CI builds reproducible.
- Dependabot is disabled so GitHub `main` never diverges from Forgejo's one-way push mirror; the weekly GitHub Actions schedule continues running `bundle-audit` to surface gem advisories.
- Runtime gems use compatible-version constraints; the lockfile records exact versions.
- GitHub Actions are pinned to full 40-character commit SHAs, with `# vN` major-version comments enforced by `make check-actions`.

Run `make update` to refresh gems manually, then run `make check` before merging the lockfile change.

## Hosting and performance

GitHub Pages (`hrafnkellbrimar/kanilros`) is the sole deployment target, triggered automatically when Forgejo `main` push-mirrors to GitHub. The workflow builds and validates the site, then deploys the generated artifact from `main`. Keeping one deployment path avoids configuration drift and makes the workflow that CI validates the same workflow that publishes production.

Netlify would be worth reconsidering if deploy previews, edge redirects, or
custom response headers become requirements. Until then, its additional build
configuration and hosting surface do not benefit this static site.

The production site uses generated HTML and one plain CSS file. It has no
client-side JavaScript, web-font downloads, theme runtime, or image pipeline.
Canonical album artwork is served by Apple Music's image CDN, while third-party
audio and video players load lazily.

## Content updates

- Add or edit releases in `docs/_data/albums.yml`.
- Add long-form release pages in `docs/_posts/`.
- Edit page copy in `docs/*.markdown`.
- Keep Spotify embeds behind the shared `docs/_includes/spotify-player.html` include.

## Search and AI discoverability

- `jekyll-seo-tag` generates page titles, descriptions, canonical URLs, and social previews.
- `docs/_includes/structured-data.html` describes Kanilrós and the five albums with `MusicGroup` and `MusicAlbum` JSON-LD.
- `docs/robots.txt` allows standard crawlers, OAI-SearchBot, and user-initiated ChatGPT fetches; the sitemap remains the canonical URL inventory.
- Every album has visible descriptive copy, artwork, release details, streaming links, and a dedicated canonical page.
- `docs/scripts/validate-site.rb` prevents missing metadata, malformed JSON-LD, and image accessibility regressions in CI.

When adding an album, update `docs/_data/albums.yml` and add a matching post with `layout: release`, `album_id`, a unique description, and social-preview artwork.

## Local commands

```bash
make serve   # development server with live reload
make build   # strict production build
make check-actions # action-pin policy and regression tests
make check   # build, SEO/HTML validation, dependency audit
make clean   # remove generated Jekyll files
```
