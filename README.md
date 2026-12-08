# Kanilrós website

The source for [kanilros.is](https://kanilros.is), the website of Icelandic underground musician Kanilrós.

## Stack

- Jekyll 4.4 with local HTML layouts
- Plain CSS with no client-side JavaScript or external font requests
- Ruby 4.0.x (`4.0.10`) and Bundler
- Forgejo primary repository (`kanilros/kanilros`) + GitHub Actions & GitHub Pages mirror (`hrafnkellbrimar/kanilros`)

The site lives in `docs/`, matching GitHub Pages conventions. Release metadata and canonical artwork live in `docs/_data/albums.yml`; each album also has an indexable page in `docs/_posts/`.

## Local development

Use `~/projects/kanilros` as the working checkout on each Mac. Run `git remote get-url origin` there and confirm that it points to the [authoritative Forgejo repository](https://bluefin.taile9b9b7.ts.net:8444/kanilros/kanilros).

Install Ruby 4.0.x (`4.0.10`) with your preferred version manager, then run:

```bash
make install
make serve
```

The development server is available at <http://localhost:4000>.

## Validation

Run the same build, metadata and JSON-LD validation, internal-link validation, and dependency audit used in CI:

```bash
make check
```

## Deployment

`kanilros/kanilros` on Forgejo is the primary development repository. Forgejo Actions (`.forgejo/workflows/ci.yml` on `bluefin-ruby`) runs `make check` on pull requests and pushes. Merged commits on Forgejo `main` automatically push-mirror (`main`-only) to GitHub (`hrafnkellbrimar/kanilros`), where GitHub Actions builds, validates, and deploys `docs/_site` to GitHub Pages. Dependabot is disabled to keep Forgejo `main` authoritative; weekly `bundle-audit` vulnerability checks still run via GitHub Actions.

Open issues and pull requests in Forgejo. Issues are disabled on the GitHub publishing mirror.

In [GitHub Pages settings](https://github.com/hrafnkellbrimar/kanilros/settings/pages), select **GitHub Actions** as the source and set `kanilros.is` as the custom domain. If **Configure Pages** returns 404, confirm both settings, then rerun the workflow triggered by the push to `main`. Scheduled runs skip deployment. After the deploy job succeeds, verify that `https://kanilros.is/` returns HTTP 200.

The push mirror uses a fine-grained GitHub personal access token owned by a maintainer. Record its expiration date (YYYY-MM-DD) in [Forgejo issue #3](https://bluefin.taile9b9b7.ts.net:8444/kanilros/kanilros/issues/3). After rotating the token, update the recorded date and confirm that Forgejo and GitHub report the same `main` commit after the next mirror sync.

See [AGENTS.md](./AGENTS.md), [OPTIMIZATION_GUIDE.md](./OPTIMIZATION_GUIDE.md), and the Forgejo Wiki (`kanilros/kanilros`) for workflow, pipeline, and maintenance details.
