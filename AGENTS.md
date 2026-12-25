# windwardline.com — operating contract

Operating contract for AI work in this repo; the global `~/AGENTS.md` still applies. Work here follows the CONVERGE cycle and delivery discipline in `FLEET.md` (windwardline/windwardline) — find → refute → verify yourself → fix → re-rank → test → update → report; enumerate the gates rather than counting them, stage explicit paths, validate before mutating, preserve standing claims, derive populations rather than curating them, and never let a harness failure read as the subject refusing. `FLEET.md` governs where it and this summary differ. The apex site of Windward Line — the Register of Divisions (Labs, Strategy, Media). Static HTML/CSS with one script, the theme lamp. Live at windwardline.com.

## Commands

Preview: `python3 -m http.server 4180` (mirrors the untracked `.claude/launch.json`). CI-equivalent: `npx --yes html-validate@9 index.html` · JSON-parse `vercel.json`.

## Gates

CI (`ci.yml`) is html-validate on `index.html` plus the `vercel.json` parse — nothing else is validated. It runs on pull requests to `main` and on every push to `main`, as one Node 24 job holding `contents: read` and nothing more, with no install step — the site carries no dependencies, so both validators are fetched per run. Push to main deploys production. A parallel `security.yml` (PRs, pushes, weekly cron; a daily cron runs only the production headers probe) gates Semgrep and secret scan; a post-deploy job asserts the production security headers. The required `Secret scan` job also runs the pinned `actions/verify-action-pins` step; a mutable third-party `uses:` reference or a full-SHA/immutable-tag comment mismatch fails that required check. An advisory Claude review runs on every eligible same-repo pull-request event via `claude-review.yml` when `github.event.pull_request.user.login` — the PR author, stable across reruns — is not `dependabot[bot]` and the base equals the repository's dynamic default branch; forks and events without the `CLAUDE_CODE_OAUTH_TOKEN` secret skip by design. Its `Review finished` job always reports and is a required check, so a merge waits for the review to end; read the review before arming auto-merge. The caller deliberately uses the fleet reusable at `@main`, so one merge updates every repo; reviews bill the owner's Claude subscription, not Console credits.

`dependabot-auto-merge.yml` merges nothing itself. On a Dependabot-authored PR from this repo — never a fork — it arms GitHub's native auto-merge, leaving the `main-requires-green-ci` ruleset as the only thing that decides whether a merge happens; it asserts that gate exists first, because `gh pr merge --auto` degrades to an immediate merge where nothing is pending. It holds for a human on major bumps, pre-1.0 versions, a release that changed maintainers, the `no-automerge` label, empty or unverifiable metadata, an unrecognised update type, or a branch with no required checks — and withdraws an auto-merge it armed earlier, since a rebase can turn a compliant PR non-compliant. Empty or unverifiable metadata and an unrecognised update type are distinct holds. `dependabot.yml` groups this repo's GitHub Actions updates into one PR; `fetch-metadata` reports the highest semver change across the whole grouped PR, so one held member holds the group and the arm-or-hold decision applies to that grouped PR. Majors that reach classification are labelled `deferred-major`. It mints a GitHub App token from the `FLEET_AUTOMERGE_APP_ID` / `FLEET_AUTOMERGE_PRIVATE_KEY` Dependabot secrets — Dependabot secrets, not Actions secrets, which a Dependabot run reads as empty rather than as an error — and degrades to `GITHUB_TOKEN` when they are absent; a push attributed to `GITHUB_TOKEN` creates no workflow run at all, so on that path the post-merge `Headers live` probe never fires. The run summary names which credential was used. Its job id carries no `name:`, so the check renders exactly `dependabot-auto-merge` — and it must never become a required check. The file is byte-identical fleet-wide; edit it in the fleet, not here.

## Laws

- CSP in `vercel.json` is the hard constraint: `default-src 'self'`, no `frame-src`, `form-action 'none'`, `frame-ancestors 'none'`. No iframe, form, or inline script/style can ship without editing `vercel.json` — the only place headers exist. The apex deliberately carries no booking embed; `/schedule` pages live on the division sites.
- Design is spec-locked: `docs/superpowers/specs/2026-07-25-apex-redesign-design.md` and the fleet-register plan. One flag rule — fixed swallowtail geometry (`M0 0 H34 L23.5 10.5 L34 21 H0 Z`; the small ≤32px cut uses `L21.5`). Marks in type or ruled geometry only, no freehand SVG paths. Renditions switch by theme token, never by markup.
- The register lists live divisions only — labs, strategy, media as of 2026-08. Divisions that stand down come off it; check history before re-adding anything.
- `fonts/` is OFL 1.1, carved out of the proprietary `LICENSE`. `fonts/OFL.txt` ships with the woff2 files; removing or splitting it breaks the license.
- `script.js` loads blocking in `<head>` so the stored theme applies before first paint.
- Contact is hello@windwardline.com. `.vercelignore` excludes `docs/` — specs never serve.

## Declared gates

The machine-readable gate set. `scripts/fleet-conformance.sh` requires this block
and the workspace done-gate hook runs every `gate:` line before a session may
finish, so what runs is what is written here rather than what a hook guessed from
`package.json`. Each key states its own boundary: `gate:` runs at session end and
must be local and quick; `release:` runs before a pull request and may be slow;
`cadence:` is scheduled or needs the live machine and is run by neither.

```fleet-gates
gate: npx --yes html-validate@9 index.html
gate: jq -se 'length == 1 and (.[0] | type) == "object"' vercel.json
```
