# Bob Hermes public pages

## Purpose and source of truth
- `NongKnot/bob-hermes-pages` contains only a small public static site:
  `index.html`, `privacy.html`, and `terms.html`, with CSS embedded in each file.
- These are the home, privacy, and terms pages for Bob Hermes, a private,
  single-user, self-hosted assistant; the assistant itself is not in this repo.
- Commit `aa2db40` explains that Google requires these pages for OAuth
  (Google account access) to leave Testing, which otherwise expires access weekly.
- No SPEC.md, FEATURES.md, PROGRESS.md, package manifest, or test suite exists.

## Build, run, and check
- No install or build step: edit the HTML directly. No Node or framework needed.
- From the repo root: `python3 -m http.server 8000 --bind 127.0.0.1`.
- Open `http://127.0.0.1:8000/`; check navigation, narrow screens, and light/dark mode.
- In another shell, run:
  `for p in index.html privacy.html terms.html; do curl -fsS -o /dev/null -w '%{http_code} %{url_effective}\n' "http://127.0.0.1:8000/$p"; done`
- Expect three HTTP 200 responses; inspect the edited text and relative links.
- Run `git diff --check` before committing. There is no automated browser test.

## Hosting and live contract
- GitHub Pages serves `main`, path `/`, through its legacy Pages build.
  Verified through `gh api repos/NongKnot/bob-hermes-pages/pages`.
- Live base: https://nongknot.github.io/bob-hermes-pages/
  Keep `/`, `/privacy.html`, and `/terms.html` reachable at that base.
- No custom domain, CNAME, workflow, or hosting config is tracked in this repo;
  Pages settings live on GitHub. Changes pushed to `main` trigger publication.
- Check deployment with `gh api repos/NongKnot/bob-hermes-pages/pages/builds/latest`.
- Preserve the single-user description and read-only Gmail/Calendar scope claims.
  Current text excludes send/delete/modify permissions and other Google services.
- Preserve disclosures about model-provider processing, no training/advertising,
  no tracking/analytics/cookies, revocation, and Google's Limited Use policy link.
- Keep the contact link and policy dates consistent with intentional text changes.

## Secrets
- This public site has no runtime secrets or environment configuration.
- Shared secret storage path: `~/Repo/Secrets`; no project-specific secret path
  is recorded here. OAuth credentials belong to the assistant, outside this site.

## Worker pitfalls to avoid
- History has one site commit; no repeated worker-error history is documented.
- Do not mistake these public policy pages for the assistant runtime or add login,
  Google API calls, credentials, tracking, or a build tool just to edit the text.
- Keep relative links working under the `/bob-hermes-pages/` project prefix;
  leading-slash links would point at the GitHub account site's root instead.
- Styles are duplicated across all three files; intentional shared visual changes
  need checking on each page. There is no shared stylesheet or theme script.
- `AGENTS.md` must remain a relative symlink to `CLAUDE.md`, not a copied file.
