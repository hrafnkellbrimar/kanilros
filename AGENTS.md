# Kanilrós contributor handoff

Forgejo `kanilros/kanilros` is authoritative for `https://kanilros.is`.
Merging to Forgejo `main` automatically push-mirrors `main` to GitHub
(`hrafnkellbrimar/kanilros`) for GitHub Pages validation and deployment.

## Context-Efficient Startup

1. Read this file and the target Forgejo issue (claim/comment before starting).
2. Read only the relevant Forgejo Wiki page (`Home`, `Development-and-Deployment`, or `Architecture-and-Pipeline`) instead of scanning the repo.
3. Read only files needed for the task; skip `docs/Gemfile.lock` and `docs/_site/` unless modifying dependencies or debugging build output.

## Compact File Map

- `docs/_data/albums.yml`, `docs/_data/socials.yml` — album & social metadata
- `docs/_posts/*.markdown` — per-album release pages (`layout: release`)
- `docs/index.html`, `docs/*.markdown`, `docs/404.html` — top-level pages
- `docs/_layouts/`, `docs/_includes/`, `docs/assets/main.css` — templates & CSS
- `docs/scripts/validate-site.rb`, `.github/scripts/check-action-pins*.rb` — validators
- `.github/workflows/build-and-deploy.yml` — GitHub Actions CI & Pages deploy (on `main` mirror push)
- `.forgejo/workflows/ci.yml` — Forgejo Actions PR validation (`runs-on: bluefin-ruby`, runs `make check`)

## Rules

- **Never commit or merge directly on GitHub** (breaks the one-way push mirror).
- Use one `<platform>/<topic>` branch and one linked Forgejo PR per issue.
- Never commit secrets, `.DS_Store`, `.aider*`, or `docs/_site/`.
- Keep all GitHub Actions pinned to 40-char commit SHAs with `# vN` comments (`make check-actions`).

## Validation

- Forgejo Actions runs `make check` automatically on every PR and push via `.forgejo/workflows/ci.yml` (`bluefin-ruby`).
- Locally, run `make check-actions` (and `make check` when Ruby `4.0.10` + Bundler are installed).

## Forgejo Agent Authentication

- Agents use `antigravity-agent` or `codex-agent` with per-machine tokens at `~/.config/plugin-db/forgejo-<platform>-token` (mode `600`).
- Over HTTPS (`https://bluefin.taile9b9b7.ts.net:8444/kanilros/kanilros.git`), use `FORGEJO_AGENT_USER=<platform>` (via `~/bin/git-credential-forgejo-agent`) and set `GIT_AUTHOR_NAME`, `GIT_AUTHOR_EMAIL`, `GIT_COMMITTER_NAME`, and `GIT_COMMITTER_EMAIL`.
