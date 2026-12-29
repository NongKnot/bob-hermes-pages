# Bob Hermes public pages

Three static pages (home, privacy, terms) for Knot's private assistant Bob. The assistant itself lives in `~/Repo/Projects/Bob`.
Google asks for these pages before its account access can leave Testing, where sign-ins ran out every week (commit `aa2db40`).

- Edit the HTML directly: no build, no tests. Look at the pages through a local server, on a narrow screen, light and dark.
- **A push to `main` publishes at once** (GitHub Pages, root folder): https://nongknot.github.io/bob-hermes-pages/
  Check with `gh api repos/NongKnot/bob-hermes-pages/pages/builds/latest`. Keep `/`, `/privacy.html` and `/terms.html` reachable.
- Google and visitors rely on what the pages promise: one user, read-only Gmail and Calendar and no other Google service,
  model provider processing, no training, advertising, tracking, analytics or cookies, how to revoke, Google's Limited Use link, the
  contact link. Change a promise only when Knot says so,
  and then the policy date too.
- Use relative links: a leading slash points outside `/bob-hermes-pages/`.
- The CSS is copied in all three files; change it in each.
- Public repo: no secret or credential, login, Google call or tracking goes in. `AGENTS.md` stays a relative link to this file.
