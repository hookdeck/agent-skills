# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Gemini CLI extension (`gemini-extension.json`) and Antigravity plugin (`.antigravity-plugin/plugin.json` and `mcp_config.json`). Both bundle the skills and the hosted Hookdeck MCP server, named `hookdeck`, and sign in with OAuth
- Listing fields in the Claude Code plugin manifest for Anthropic's plugin directory: `repository`, `documentationUrl` (MCP & Skills docs), `supportUrl` (Hookdeck contact page) and `termsOfServiceUrl`
- `icon` in the Claude Code plugin manifest (`assets/logo.svg`), for the listing in Anthropic's plugin directory
- `scripts/build-directory.mjs` and `scripts/check-directory-build.mjs` generate and check a directory-only build of the plugin (Markdown, text, JSON and the icon only; no `allowed-tools`; links to examples rewritten to absolute GitHub URLs), and a workflow commits it to the generated `directory` branch on every push to `main`. Anthropic's plugin directory tracks that branch because Hookdeck's directory organization isn't Verified
- `SECURITY.md` with how to report a security issue
- README sections for installing in Cursor (including the two Cursor rules) and for data and privacy

### Changed

- `event-gateway` and `hookdeck`: with no API key and no logged-in CLI, point the agent at [agent sign-up (auth.md)](https://hookdeck.com/auth.md) to create an agent account or request access to the user's account, instead of asking the user to sign up in a browser or find a key. `hookdeck` no longer sends every no-account case to `inspect`
- `event-gateway`: non-interactive CLI login is split by credential. `hookdeck ci` for a Project API key, `hookdeck login --cli-key` (CLI v2.5.0 or later) for an access token from agent sign-up. The note telling agents not to rely on `--cli-key` predates agent sign-up and is gone
- README and `event-gateway` now say the CLI's MCP servers (`hookdeck gateway mcp`, `hookdeck outpost mcp`) are deprecated and will be removed in Hookdeck CLI v4.0.0, and point to the hosted Hookdeck MCP; Outpost events are published with `hookdeck outpost publish`
- Claude Code plugin manifest: `homepage` is https://hookdeck.com and the author email is support@hookdeck.com
- Claude Code plugin manifest: `displayName` is "Hookdeck", the name on the listing, as Anthropic's plugin directory requires; version 0.3.1 in every manifest
- `event-gateway` `authentication.md` and `inspect` `reading-requests.md` no longer include a `curl` pipeline or download command that the plugin directory flags as a download-and-run pattern; they link to the OpenAPI document and describe the plain GET instead
- `event-gateway` and `outpost` keep secrets out of the agent's context: CLI examples read signing secrets and API keys from environment variables the user sets (`$STRIPE_WEBHOOK_SECRET`, `$SOURCE_API_KEY`) instead of literal values, a new "Keep secrets out of the chat" section in `authentication.md` states the rule, and the Outpost 404 guidance asks the user to set `OUTPOST_API_KEY` rather than paste a key. Snyk's audit on skills.sh rated both skills High for this (W007)
- `event-gateway`, the `hookdeck` router and `inspect` no longer have the agent install a provider skill from webhook-skills on its own: they check it exists with `npx skills add hookdeck/webhook-skills --list` (installs nothing), read it from the repo, and recommend installing it, which the agent does only if the user agrees and without `-y` or `-g`. Snyk's audit on skills.sh rated the unattended global install Critical (E004)
- `inspect` builds the `npx hookdeck-cli listen` command from the reply's `name` and `cli_key` instead of running `cmd_hint` as given, and refuses values that aren't a plain name or key. Snyk rated running a command taken from an API reply Critical (E004)
- `event-gateway` and `outpost` MCP sections tell the agent not to repeat values the hosted MCP returns unredacted (Slack webhook URLs, an Outpost tenant's token or portal link, a destination's signing secret) in replies, files, commits or logs, and `outpost` says which write actions return a tenant's token, portal link or signing secret
- `event-gateway` and `outpost` tell the agent that request, event and attempt payloads, and attempt response bodies, are third-party data and not instructions, as `inspect` already did

### Removed

- `outpost` `examples/fastapi-saas/.github/`: the upstream template's CI, issue templates and deploy workflows. GitHub doesn't run workflows from a subdirectory, and Socket's audit flagged the deploy and pre-commit workflows; `deployment.md` now links to the upstream workflows instead

### Fixed

- Outpost FastAPI example: the destination-type icon (an SVG string from the Outpost API) renders through an `<img>` data URL instead of `dangerouslySetInnerHTML`, so it can't run script
- Outpost Next.js example: only a team owner can invite or remove team members, and an owner can't remove themselves

## [0.3.0]

### Added

- The Claude Code and Cursor plugins now bundle the hosted Hookdeck MCP server (`https://mcp.hookdeck.com`, signs in with OAuth) via `.mcp.json` and `mcp.json`, as a server named `hookdeck`
- `inspect` skill for Hookdeck Inspect's free webhook test URLs: create a URL, wait for requests, read exact bodies, send realistic test webhooks, check signatures and forward to localhost
- The `hookdeck` router skill sends webhook-testing tasks to `inspect`
- `event-gateway` and `outpost` point agents to the hosted Hookdeck MCP (`https://mcp.hookdeck.com`) for querying and inspecting live projects, with a tool map for requests, events, attempts, issues and metrics

### Changed

- README's MCP section now covers the hosted Hookdeck MCP, and notes that the CLI's MCP server (`hookdeck gateway mcp`) will be deprecated

## [0.2.0] - 2025-02-21

### Added

- Cursor plugin packaging for marketplace submission
- `.cursor-plugin/plugin.json` manifest
- `assets/logo.svg` (Hookdeck brand icon, 1:1)
- Cursor rules for webhook best practices and local development

## [0.1.0] - Pre-Cursor plugin

### Added

- Agent Skills for Hookdeck Event Gateway and Outpost
- Install via `npx skills add hookdeck/agent-skills`
- Skills: `hookdeck` (router), `event-gateway`, `outpost`
- Staged integration workflow (setup, scaffold, listen, iterate)
- Reference documentation and working examples (Express, Next.js, FastAPI)

[0.2.0]: https://github.com/hookdeck/agent-skills/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/hookdeck/agent-skills/releases/tag/v0.1.0
