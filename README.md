# takeagent-skill

A portable instruction package for using [TakeAgent](https://takeagent.ai) from an AI assistant. This standalone repository contains the public skill, installation guides and landing page.

**Access follows the user's TakeAgent account.** The skill starts in Free mode with local guidance and workbook help. It automatically checks an authorized connection and follows the verified plan and permissions. No tier selection is needed. Connected tools require the user's own OAuth connection and an eligible TakeAgent tier. Installing the skill never upgrades an account.

The skill checks the connected account and reminds signed-out users to log in, once per session. It never assumes a disconnected user is Free. For a verified Free/plan-restricted user who requests connected features, it suggests an eligible tier once per session—**Agent EP** for agent-only tools; **EP, Plus, or Pro** for the project dashboard and export report (not on Free or any Agent plan); **Plus or Pro** for recoupment lifecycle scenarios on the dashboard.

## Install

**[Download takeagent-skill.zip](https://github.com/jongos/takeagent-skill/releases/latest/download/takeagent-skill.zip)** · [Release notes and checksum](https://github.com/jongos/takeagent-skill/releases/latest) · **[Visit the landing page](https://jongos.github.io/takeagent-skill/)**

Upload the ZIP where skills are supported, or use the folder at skills/takeagent-skill. See [platform setup](skills/takeagent-skill/references/setup.md) for Claude, ChatGPT, Gemini and Grok.

| Surface | Package use | Connected access |
|---|---|---|
| Claude | Custom Skill ZIP; Claude Code skill folder | Remote OAuth MCP connector, subject to client availability |
| ChatGPT | Host skill facility where offered; otherwise project instructions/files | Custom MCP server where enabled |
| Gemini CLI | Agent Skills folder | Compatible HTTP/OAuth MCP setup |
| Gemini app | Custom instructions/Skill/Gem where offered | Not established by this release |
| Grok | Canonical skill folder on capable Grok Bot hosts; instructions/files on other surfaces | Remote OAuth MCP on capable Grok Bot hosts; guidance only elsewhere |

These are supported packaging/setup paths, not claims of completed end-to-end client certification. There is no universal installer across all four consumer apps.

## What it covers

Film-finance education, account checks, project discovery, budget/funding review, scenarios (including timing shocks), cash-flow timing and debt-interest inputs, collateral review, vendor cost-export previews and taxonomy crosswalk, saved-version interpretation, investor/risk workflows, imports, Plan Builder, exports, and account management. Discovered tools can also compare/save named draft plans, handle eligible temporary context, and preview optional vendor reports under explicit consent. Website workflows handle working-project edits and features not exposed as tools. See [coverage](skills/takeagent-skill/references/workflows.md).

## Current limitations

- Anonymous TakeAgent API/MCP access is not implemented by this package. Free educational mode is host assistance; signed-in Free users can ask basic questions in the web Assistant with one confirmed budget attachment per question.
- The service currently rejects Free MCP use. Paid rights, quotas and ownership are enforced server-side, not by this text.
- Named draft saves are scoped proposals, not working-project edits. Hosted reasoning and other unavailable operations use website handoffs.
- Billing/enrollment availability must be checked in TakeAgent. Choosing EP is not proof of activated access.
- Named-client OAuth/tool/revocation acceptance remains required.

## Build and check

Installing and using the skill requires no Python dependencies. Building and validating releases requires Python 3.10+ plus the pinned YAML/Markdown parser dependencies in requirements-build.txt.

```sh
python -m pip install -r requirements-build.txt
python scripts/sync_version.py --check
python -m unittest discover -s tests -v
python scripts/package_skill.py
```

Produces dist/takeagent-skill.zip and its SHA-256 receipt from one bounded, validated snapshot and an explicit file allowlist. Inputs use normalized line endings for reproducible builds. Packaging rejects linked/reparse paths, escaping or unshipped local references, and unsafe Markdown link schemes. Validate in a trusted checkout; the builder is not a sandbox against concurrent hostile filesystem changes. A checksum is an integrity check, not a publisher signature. It never packages the private app, local credentials or Git history. Review the [acceptance checklist](docs/acceptance.md) before labeling a release production-verified.

The supplementary skill-creator validator mentioned in historical diary entries was a maintainer check, not a hidden build requirement. The reproducible public validation commands are listed above.

Change VERSION, then run python scripts/sync_version.py to update the landing-page version badge. README install links and the landing page always download from GitHub’s latest published release URL until a matching tag is published; only the badge tracks VERSION ahead of publication. CI rejects version drift. On release publication, CI rebuilds the tagged source and compares the downloaded ZIP and checksum byte-for-byte; a follow-up workflow syncs VERSION on default branch when needed.

The skill keeps research provenance private and follows TakeAgent's concise, answer-first editorial standard. Conditions appear only where they change the answer or next step. CI scans Git history and the expanded package for secrets; only the allowlisted instruction files enter the ZIP. TakeAgent service access remains governed by account permissions and the TakeAgent Terms of Service.

See the [hardening review](docs/security-review-2026-11-16.md) for fixed findings, test evidence and remaining platform-acceptance limits.

## Host boundaries

This package supplies instructions, not executable enforcement. The service enforces account permissions; each AI host controls tool execution, credentials and memory. Once-per-conversation reminders and resistance to instructions embedded in documents remain unverified host/model behaviors. See the [host limitations](skills/takeagent-skill/references/setup.md#host-memory-and-enforcement) and [behavioral acceptance plan](docs/acceptance.md).

## License

Licensed under the MediaHedge License. Use is permitted only as allowed by the TakeAgent Terms of Service at https://takeagent.ai/terms. See [LICENSE](LICENSE).

Earlier repository releases through v0.1.8 were distributed under the MIT License. The self-hosted DM Sans fonts use the [SIL Open Font License 1.1](docs/fonts/DM-Sans-LICENSE.txt). Redistributors of the Pages site must retain the font license as well.
