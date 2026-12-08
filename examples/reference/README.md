# Reference examples: real capabilities only

Every record here describes a real, public capability, built from its own sources (repository, registry, vendor documentation). Each value carries a `provenance` entry or a source comment. Nothing is invented: where no real record exists, this page says so instead of filling the gap.

Validate: `node bin/capability-manifest.js validate examples/reference` (13 valid, 0 errors, 0 warnings).

## by-type/: all 11 `capabilityType` values

| Type | Record | Capability | Origin |
|---|---|---|---|
| `skill` | `skill/webapp-testing` | Anthropic webapp-testing | Mission 4 production set |
| `skill` | `skill/caveman` | Caveman | Mission 4 production set |
| `mcp_server` | `mcp_server/playwright-mcp` | Playwright MCP (4 publications) | Mission 4 production set |
| `mcp_server` | `mcp_server/context7-mcp` | Context7 MCP (4 publications) | Mission 2 `market-data`, **re-observed** 2026-12-08 |
| `agent` | `agent/goose` | goose | Mission 2 `market-data` (unchanged) |
| `plugin` | `plugin/caveman-plugin` | Caveman plugin | Mission 4 production set |
| `tool` | `tool/pr-agent` | PR-Agent | Mission 4 production set |
| `library` | `library/pdfplumber` | pdfplumber | Mission 4 production set |
| `framework` | `framework/browser-use` | browser-use | Mission 4 production set |
| `workflow` | `workflow/claude-code-action` | Claude Code Action (CI) | Mission 4 production set |
| `application` | `application/jan` | Jan (desktop app) | **New**, observed 2026-12-07 |
| `platform` | `platform/dify` | Dify | **New**, observed 2026-12-07 |
| `service` | `service/tavily-search-api` | Tavily API (hosted REST API) | **New**, observed 2026-12-07 |

`application`, `service` and `platform` are still *proposed* types pending Mission 2 approval; these records show how the proposed definitions apply to real capabilities. `plugin` and `workflow` are in the same position.

Choices worth checking with the owners:
- **goose** also describes itself as a desktop app and a CLI. Mission 2 recorded it as an `agent` because it plans and runs tasks with tools. It is the real example of the `application`/`agent` boundary.
- **Jan** is an `application` (a person works inside its interface); Dify is a `platform` (it hosts adopters' own workflows and agents); Tavily is a `service` (the vendor runs it and adopters call it).

## Context7: a Mission 2 record brought up to date

`mcp_server/context7-mcp` is Mission 2's `market-data/context7` record (researched 2026-11-16), re-checked field by field against live sources on 2026-12-08: the GitHub API, npm, the official MCP Registry, the server's own source, context7.com's plans and API guide, and NVD. What the re-check found:

- **Version moved:** 4.7.1 in Mission 2's record, 4.9.7 now (npm and MCP Registry, published 2026-12-07).
- **Hosts now have evidence per publication:** Mission 2's hosts were moved by heuristic when C14 removed the capability-wide field. The README's install sections document the same seven hosts for both the npm package and the hosted endpoint, so they are now recorded with `basis: convention`.
- **Facts added:** lifecycle signals, the MCP Bundle publication, the five tools (two stable, three experimental), cost (Free 1,000 calls a month; Pro $10 per seat), and the security history: CVE-2026-75130 ("ContextCrush", CVSS 3.1 9.0 from VulnCheck), fixed in production on 2026-02-23 according to the researchers who reported it.
- **Left out on purpose:** `maturity` and `lifecycleStatus` (no source states them) and Mission 2's `x-classification` (Mission 2's own judgement, not a sourced fact).

Mission 2's copy still says 4.7.1. Mission 2 owns that record, so it has not been changed here.

## Completeness levels: which real records show which level

| Level | Real records |
|---|---|
| `none` | **None.** Every real record has a description and an interface |
| `discoverable` | `agent/goose` (needs a lifecycle signal to reach `assessable`) |
| `assessable` | **None.** Real records either lack the lifecycle signal or already state `setup`, contact and limitations |
| `adoptable` | All other 12 records |
| `governed` | **None.** It needs a recorded risk assessment, and no capability has one yet (all are `riskTier: unassessed`, Mission 3) |

Mission 2's other 13 `market-data` records are real too, and 11 of them are at `discoverable`. They are not copied here to keep one record per capability; they can be added if a second `discoverable` example is wanted.

## Maturity

**No real record has a `maturity` value.** Maturity is assigned by Mission 2 for use in this organisation, and no source states it. The three definitions are in the standard (§4.5) and the Mission 2 guidance (§3.6).

## Open gaps

- Real records for `none`, `assessable` and `governed`, and for `prototype`, `pilot` and `production`, need real inputs: a minimal submission, a lifecycle signal added to a `discoverable` record, a Mission 3 assessment, and Mission 2's maturity decisions.
- The three new records did not read each vendor's terms in full. Dify's license is recorded as a `LicenseRef` (modified Apache 2.0) and Tavily's as a link to its Platform Terms.
