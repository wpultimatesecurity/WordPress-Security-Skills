# Changelog

All notable changes to this repository will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- `wp-hardening-best-practices`: block log, export, SQL dump, and backup file types (not
  only `debug.log`) and directory listings in the Apache and nginx rules; explain that
  `.htaccess` is ignored under `AllowOverride None` and by nginx/Caddy, so rules must go
  in the config production loads; add post-deploy verification and Mistake 9. Fix the
  nginx dotfile rule so it no longer blocks `/.well-known/` (ACME certificate renewal).

## [1.0.0] - 2026-09-29

First tagged release: 27 skills, eval scenarios, and validation tooling.

### Added

- `security-auditing-code-review`: audit rigor adapted, in WordPress terms, from the
  methodology of Cloudflare's MIT-licensed `security-audit` skill. Adds guidance vs full
  review operating modes; a boundary-and-result requirement for confirmed findings
  (lower-trust principal, input, bypassed control, crossed boundary, affected resource,
  result); three verdicts (`confirmed`, `needs_validation` with exact blocker and
  validation plan and no severity, `rejected` with the governing control); new
  `references/severity-anchors.md` with WordPress examples and the high-vs-medium test;
  anti-patterns for same-principal authority, guessed deployment controls, and checklist
  deviations reported as findings; and the severity-calibration eval scenario.
- `security-auditing-code-review`: `references/attack-classes.md` (access control
  beyond presence checks, business logic, feature abuse and data leakage, second-order
  and chained paths, wildcard, obvious exposures, in WordPress terms) and
  `references/full-audit-workflow.md` (local-only execution safety, coverage ledger
  states, hunting waves with coverage critics, independent disprove-first validation,
  final record check, quick/standard/deep profiles, budget, and re-audit rules). Report
  template gains a Coverage section; audit checklist gains a beyond-the-sink-sweep pass;
  new export-feature-abuse eval scenario.
- `security-auditing-code-review`: `references/resource-exhaustion.md` (amplification,
  accumulation, scheduling, and operator-paid spend classes with a finding bar and
  local-only validation), linked from the attack classes.
- Domain enrichments adapted from the same methodology: erasure of derived copies and
  safe export files (`user-data-protection-privacy`); per-site data in network-wide
  storage (`multisite-security`); second factor on every authentication path, recovery,
  application passwords, login-state caching, and OAuth `state`
  (`authentication-session-security`); `postMessage` origin checks, raw HTML sinks, and
  prototype pollution (`gutenberg-block-editor-security`); client-side DOM sinks after
  server escaping (`output-escaping`); CI secrets with `pull_request_target`, SHA-pinned
  actions, and verified update packages (`dependency-supply-chain-security`).
- New skill `ai-llm-integration-security`: model output as untrusted input, prompt
  injection from lower-role content, capability-bound tools and Abilities API abilities,
  server-verified confirmation for destructive actions, permission-filtered retrieval,
  server-side provider keys with spend caps, allowlisted tool dispatch;
  `references/threat-model.md` (injection sources, tool risk tiers, review checks) and
  the support-assistant eval scenario.
- Markdown integrity validation: new repository-owned `scripts/validate-markdown.py`
  (fence balance, missing separator rows, unescaped-pipe column counts; check-only)
  wired into `validate-skills.sh` after content validation, plus a fixed unescaped
  pipe in the authentication cheatsheet throttle table.
- Complete progressive-disclosure routing: every skill's `SKILL.md` now ends
  Step-by-step implementation with a `### Supporting references` table routing every
  reference artifact by load condition; enforced by `validate-skills.sh`, scaffolded
  by `add-skill.py`, and documented in `CONTRIBUTING.md` and `README.md`.
- `security-auditing-code-review`: standalone `references/report-template.md` (review
  context with immutable revision and explicit Unknowns, confirmed findings with
  evidence/data flow and exploit prerequisites, unverified leads vs hardening,
  verification performed, residual limitations; no blanket sign-off on incomplete
  scope). Workflow, checklists, and the nonce-without-capability scenario rubric
  aligned to the template.
- Eval scenario contracts: one JSON per skill under `eval/scenarios/` (task prompt +
  expected review steps + acceptance criteria), a documented evaluation protocol with
  stated limits, and structural schema/coverage validation. Scenarios are prompts and
  rubrics, not executed behavior tests.
- Frontmatter hardening: every skill now declares `compatibility` (accurate PHP 7.4
  syntax baseline; per-example version requirements stay in context) and
  spec-compatible scalar `metadata.tags`; both enforced by validators and CI.
- Validation tooling: `scripts/validate-content.py` (strict metadata + scenario
  validation, refuses incomplete drafts), `scripts/add-skill.py` scaffolding generator,
  `scripts/smoke-install.py` install/discovery smoke, and the official `skills-ref`
  validator wired into CI alongside the existing structural checks.
- `security-auditing-code-review`: `scripts/scan-security-sinks.sh`, a read-only
  heuristic sink/entry-point inventory (documented limits; not an audit).
- `secure-plugin-development`: `references/decision-tree.md` — route by entry path and
  data/policy branches instead of loading every skill.
- `docs/ai-authorship.md`: what AI assistance and automated validation do and do not
  establish; no human-review claim is made.
- Content additions: git secret-leak response procedure, mass-assignment allowlist
  pattern, per-route rate-limit caveats, REST response minimization, consent-manager
  tracker gating, bot/abuse controls, and a consolidated `go-live-checklist.md`.
- CI installs ripgrep/PyYAML/skills-ref, runs official per-skill validation and an
  isolated install smoke before the existing structural checks.
- 3 new skills closing the last core coverage gaps: `authentication-session-security`,
  `security-headers-csp`, and `dependency-supply-chain-security`.
- 12 core skills:
  `ajax-security`, `settings-options-security`, `http-api-ssrf-prevention`,
  `shortcode-block-security`, `object-injection-deserialization`, `filesystem-security`,
  `secrets-credentials-management`, `cron-background-job-security`, `multisite-security`,
  `gutenberg-block-editor-security`, `wp-cli-security`, `woocommerce-security`.
- Targeted enhancements to the first 11 skills (open redirects, header/JSON nonces,
  privilege-escalation patterns, `%i` identifier examples, SVG/double-extension handling,
  REST schema/field permissions, extended audit grep patterns, XML-RPC/REST enumeration
  hardening, WooCommerce/privacy cross-links).
- Extended `scripts/validate-skills.sh` with line-count guard, "Use when" description check,
  nonce+capability heuristic, and optional PHPCS/WPCS integration.
- Extended `.github/workflows/validate.yml` with external link checking, README-sync
  reminder, and pinned PHPCS + WordPress Coding Standards step.
- README: scoped security/verification claims (examples are integration examples,
  validation limits, PHP 7.4 end-of-life note) and a "Get better results" usage guide.
- Authentication skill: corrected revocation guidance — core auth cookies embed a
  fragment of the stored password hash, so password changes already invalidate old
  cookies; session destruction is defense in depth for stored tokens.
- AJAX, dependency, and cron references relabeled as integration examples with exact
  prerequisites; the dependency reference ships a real computed SRI hash and fails
  closed on CDN source mismatches instead of passing unverified scripts through.
- SECURITY.md: documents what validation does not prove and the pre-publication
  secret/history review.

### Changed

- README rewritten for clarity: quick start, one skill catalog grouped by topic,
  collapsible per-agent installation, and consolidated limitations.

### Fixed

- CI: installs ripgrep (GitHub runners do not ship it); the reference link check now
  verifies URL values, hard-fails on 404/410 references, and scans the checkout plus
  reachable Git history for secrets (checksum-verified Gitleaks) using a committed
  `.gitleaks.toml` whose single allowlist entry covers one documented fictional
  credential example. Dead developer.wordpress.org links fixed.
- PHPCS details in reference files (missing `@package`, explicit enqueue args).
- README: repository URL updated to the canonical `wpultimatesecurity/WordPress-Security-Skills`
  location after the GitHub transfer (old links redirect, but the prompt and docs now point
  at the new org directly).

### Added (initial)

- 11 core skills: `secure-plugin-development`, `input-sanitization-validation`,
  `output-escaping`, `nonces-csrf-protection`, `capability-permission-checks`,
  `sql-injection-prevention`, `file-upload-security`, `rest-api-security`,
  `security-auditing-code-review`, `wp-hardening-best-practices`,
  `user-data-protection-privacy`.
- Public security policy.
- GitHub issue and pull request templates.
- Coverage matrix for current and candidate WordPress security skills.
- Local skill validation script and GitHub Actions workflow.
- Root `.gitignore` for local, cache, and generated artifacts.

[Unreleased]: https://github.com/wpultimatesecurity/WordPress-Security-Skills/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/wpultimatesecurity/WordPress-Security-Skills/releases/tag/v1.0.0
