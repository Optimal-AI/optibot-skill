# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Troubleshooting rows for the trial review limit (`TRIAL_REVIEW_LIMIT_REACHED`) and the organization review limit (`MAX_REVIEW_LIMIT_REACHED`). Both are HTTP 429 like the daily limit, but waiting for the daily reset does not help, so the skill tells the agent not to retry.
- A troubleshooting row for a review refused because the organization used the reviews included in its plan and its Agent Credits balance is too low (HTTP 402, `REVIEW_BALANCE_TOO_LOW`, CLI exit code 3). The agent tells the developer to add Agent Credits at the link in the message and does not retry.
- Troubleshooting rows for the two security scan refusals: no subscription (HTTP 402, CLI exit code 7) and not enough Agent Credits (HTTP 402, CLI exit code 3).
- A note in Prerequisites that these refusals need the CLI release after 0.11.0, that the rows apply only when the CLI reports their code or exit code, and that the "Your plan does not include code reviews" message of an older CLI does not tell the agent which cause applies.

### Changed

- The "Plan doesn't include reviews" row applies only to a 402 without a `code`, so an agent no longer tells a developer who has a plan to upgrade it.
- Agent-mode rounds are described as counting as one review each, paid from Agent Credits past the plan's monthly allowance where the plan allows that, instead of "one billed review" and "one review from your daily quota".

## [1.3.2] - 2026-09-28

### Fixed

- The PATH check for a stale CLI on Windows uses `where.exe optibot`. In PowerShell, plain `where` is an alias for `Where-Object`, so `where optibot` printed nothing instead of the CLI's location.

## [1.3.1] - 2026-09-28

### Fixed

- The skill checks the installed CLI's version, not only that an `optibot` command exists. A CLI below 0.4.0 — which includes the deprecated unscoped `optibot` package, reporting `0.1.0` — is replaced with `@optimalai/optibot` after uninstalling the old package, since both provide the `optibot` command. On those versions `optibot status` fails with `Unexpected token '<'`. Plugin copies installed before the scoped-name fix installed the unscoped package, and the fix never reached them because the plugin version was not bumped with it.

### Changed

- `meta` in the documented `--json` response shape is `{ mode, durationMs }`. The `model` and `provider` fields documented in 1.3.0 are gone: the service no longer reports them.

## [1.3.0] - 2026-09-16

### Added

- README coverage of agent review mode: a "Review as an agent" entry in What It Does, a row in the Usage table, and an Agent review mode section giving the command, what it returns, the CLI 0.8.0 minimum, and a pointer to the same review through the Optibot MCP server's `review_agent` tool.
- The skill's `description` frontmatter names agent review mode, so Claude Code loads the skill when a coding agent wants structured findings rather than only when a person asks for a review.

### Changed

- Agent-mode finding ids are described as labels within one response rather than as stable keys. The service derives an id from the reviewer's own wording and the reviewer rephrases itself on every call, so the same defect comes back under a different id on the next round. The resubmit guidance now says to compare the file, the line range, and the category instead.
- `meta` in the documented `--json` response shape names its `model` and `provider` fields, which the service always sends.
- The Agent review mode section states that agent mode needs CLI 0.8.0 or later, and what to tell the user when an older CLI answers `--agent` with `unknown option`. The file already gave a minimum version for `optibot setup ci`.
- `missingContext`, `reviewCount`, `isOptibotInstalled`, and `meta` are marked optional in the documented response shape. The CLI types them as optional because older and self-hosted backends may omit them, so an agent has to check each one is present before reading it. A response with nothing to ask for omits `missingContext` entirely rather than sending an empty array.
- The documented `category` values are the service's real closed set — `bug`, `security`, `performance`, `refactor`, `tech-debt`, `duplicate`, `style`, `documentation`, `test`, `other`. The previous example named `maintainability`, which the service never returns, and the resubmit guidance asks an agent to match findings on category.
- The Full mode entry in the ways-to-run overview describes what full mode is good at — multiple server-side passes, following a change across files, and a Summary and File Comments a reviewer can take into a pull request — rather than listing what it costs.
- Both references to the MCP `review_agent` tool, and the one in the README, name the version that carries it: `@optimalai/optibot-mcp` 1.6.0 or later. On an earlier version the host has no such tool, and the skill now says to use the CLI instead.
- The Interpreting Results field list includes `inPatch`, which tells an agent whether a finding sits inside the diff or in the surrounding context. It was in the response shape but missing from the summary an agent may read on its own.
- Interpreting Results explains the unlimited-quota sentinel: an account with no daily cap gets `9007199254740991` for `reviewCount.limit` and `reviewCount.remaining`, and the agent should say there is no daily limit instead of reporting that number.

### Fixed

- `.claude-plugin/marketplace.json` had been left at 1.0.0 while `.claude-plugin/plugin.json` moved with each release. Both now carry the same version, so the marketplace listing matches the plugin it installs.

## [1.2.1] - 2026-08-21

### Added

- A "Ways to run agent mode (and when to use each)" overview near the top of the Agent review mode section, orienting a coding agent among its choices: the raw agent review, the missing-context resubmit (noting the CLI also auto-resubmits), pre-attached `--related`/`--diagnostics` context, and full mode for a human reader. Each entry cross-references the existing detailed section rather than duplicating it.
- A note that the same agent-mode review is available through the Optibot MCP server's `review_agent` tool for MCP hosts such as Cursor and Claude Desktop, where the host re-calls the tool with `relatedPaths` when the reviewer reports missing context.
- The `--max-agent-rounds <1-3>` flag, which caps how many review rounds the CLI runs including its automatic resubmit on `missingContext`. The default is 2; `1` turns the auto-resubmit off for a single deterministic pass, and `3` allows one extra round for a large cross-file change. Each round is one billed review, which is why the range is capped.

## [1.2.0] - 2026-08-17

### Added

- Agent review mode guidance in SKILL.md: when the caller is a coding agent that already holds the working copy, it runs `optibot review --agent --json` (optionally with `--related` and `--diagnostics`) for fast, structured findings instead of human-facing prose.
- The `missingContext` resubmit loop: read the named files and re-run with `--related`, capped at about two rounds (each round spends one review from the daily quota).

### Changed

- The Interpreting Results section now covers agent mode's structured `AgentReviewResponse` findings alongside the existing full-mode Summary and File Comments guidance.

## [1.1.1] - 2026-05-20

### Changed

- SKILL.md no longer embeds GitHub Actions YAML inline — CI setup guidance now points at the canonical docs and the `optibot setup ci` flow.
- Reworded the older-CLI fallback so it references the per-provider contract instead of the removed inline snippet.

## [1.1.0] - 2026-04-30

### Changed

- Restructured the Authentication section as a decision tree: dev-machine login, CI/CD setup, and "already inside a CI runner" each get explicit guidance.
- The skill now routes CI/CD-related requests (GitHub Actions, GitLab CI, Jenkins, `OPTIBOT_API_KEY`) through `optibot setup ci` — the new guided CI onboarding command in CLI 0.4.0.
- CI/CD section updated to reflect that the canonical setup is `optibot setup ci`. The GitHub Actions template remains as a reference for users who already have a key.
- Added explicit fallback note for users on CLI < 0.4.0 (use `optibot apikey create <name>` instead).

## [1.0.0] - 2026-03-11

### Added

- Initial release of the Optibot Claude Code plugin
- Skill for running AI code reviews (local changes, branch comparison, diff files)
- Authentication support (interactive login and API key)
- API key management (create, list, delete)
- CI/CD integration guidance (GitHub Actions)
- Troubleshooting reference table
