# Discord Management MCP

Safe-by-default Discord management from any MCP client

[![CI](https://github.com/TheStreamCode/discord-management-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/TheStreamCode/discord-management-mcp/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![npm](https://img.shields.io/npm/v/discord-management-mcp.svg)](https://www.npmjs.com/package/discord-management-mcp)

![Discord Management MCP hero](https://raw.githubusercontent.com/TheStreamCode/discord-management-mcp/main/assets/discord-management-mcp-hero.webp)

Discord Management MCP is a local Model Context Protocol (MCP) server for inspecting, backing up, and managing Discord guilds. It runs over stdio, keeps the bot token and backup files on the operator's machine, and places confirmation, backup, and restore guards in front of every mutation. It ships 54 tools across guild inventory, moderation, roles, channels, server settings, backups, and restore planning.

It works with any MCP client that supports local stdio servers, including Claude Desktop, Claude Code, Cursor, VS Code, Codex, Windsurf, and Cline. This independently developed project is not affiliated with, endorsed by, sponsored by, or approved by Discord Inc.

## Install

Run the server from npm with one command:

```bash
npx --yes discord-management-mcp
```

Register a local stdio server with command `npx`, arguments `["--yes", "discord-management-mcp"]`, and `DISCORD_TOKEN` in the environment. The [setup guide](docs/setup.md#4-configure-the-mcp-client) shows client-specific configuration for Claude Desktop, Claude Code, Cursor, VS Code, Codex, Windsurf, and Cline.

The package is published on npm as `discord-management-mcp` with MCP registry metadata for `io.github.TheStreamCode/discord-management-mcp`.

## Quick start

1. **Create the bot.** In the Discord Developer Portal, create an application, open Bot, and reset the token. That token is the only credential the server needs.
2. **Invite it.** Generate an OAuth2 URL with the `bot` scope and the permissions you need, then move the bot role above the roles it must edit.
3. **Copy the server ID.** Enable Developer Mode, right-click the server icon, and select Copy Server ID. This number is the `guildId` argument.
4. **Register the client.** Add the stdio server with `DISCORD_TOKEN` in `env`, or put the token in `.env.local` in the working directory.
5. **Verify and back up.** Ask the client to run `discord_list_guilds`, then `discord_backup_create` for your server, and check `coverage.channels.complete`.

Example first request:

```text
Use discord_list_guilds, then discord_backup_create for the server I name, and report the backup ID and coverage.
```

Then change things only through the guarded path. Every mutation needs an audit reason:

```json
{
  "guildId": "123456789012345678",
  "confirm": true,
  "reason": "Create the approved community announcements channel"
}
```

High-impact operations also require a guild-matched `backupId` unless the operator explicitly accepts `allowWithoutBackup: true`. The [tool catalog](docs/tools.md) lists the exact policy for every mutating tool.

## Features

- **Local by design.** The bot token, snapshots, restore plans, and stdio transport stay on the operator's machine. No hosted relay or public HTTP listener is involved.
- **Broad tool coverage.** 23 read-only tools for inspection and 31 mutating tools for moderation, roles, channels, settings, and backups.
- **Preview, then apply.** Backups can be diffed and turned into a restore plan before anything changes, and plans carry a hash that apply verifies.
- **Backup before risky changes.** JSON schema v2 snapshots record channel coverage and can be required for high-impact mutations.
- **Truthful recovery.** Restore apply writes a fresh pre-restore backup and reports skipped, lossy, applied, and failed operations with `NOT_RESTORED` warnings.
- **Explicit safety matrix.** Every Discord mutation requires `confirm: true` and a non-empty reason; emergency incident actions stay available without a backup.
- **Opt-in privileged intents.** Message content and guild member tools stay off until enabled in both the server and the Discord Developer Portal.

See the [tool catalog](docs/tools.md), [safety and backups](docs/safety-and-backups.md), and [design and trust boundaries](docs/design.md) for details.

## Requirements

- Node.js 24 or newer.
- A Discord application with a bot token.
- The bot invited to the target guild with only the permissions required for the intended tools.

`ENABLE_MESSAGE_CONTENT` and `ENABLE_GUILD_MEMBERS` are opt-in and require the matching privileged intents in the Discord Developer Portal. Discord reviews privileged intent usage at 10,000 users and approved apps must reapply annually. See [configuration](docs/configuration.md) for details.

## Configuration

Configuration is read from the process environment first, then from `.env.local` in the working directory. Boolean values accept `true`/`false`, `yes`/`no`, `on`/`off`, or `1`/`0`.

| Variable                 | Purpose                                                                              | Default   |
| ------------------------ | ------------------------------------------------------------------------------------ | --------- |
| `DISCORD_TOKEN`          | Discord bot token from Developer Portal > Bot > Token                                | Required  |
| `BACKUP_DIR`             | Relative directory for local JSON backups; it must stay inside the project directory | `backups` |
| `LOG_LEVEL`              | Stderr log level: `error`, `warn`, `info`, or `debug`; logs are JSON lines           | `info`    |
| `ENABLE_MESSAGE_CONTENT` | Enables message-content tools and requires the Discord Message Content intent        | `false`   |
| `ENABLE_GUILD_MEMBERS`   | Enables the Guild Members gateway intent for workflows that require it               | `false`   |

See the [configuration reference](docs/configuration.md) for token rules, logging behavior, and privileged-intent setup.

## Privacy and security

Everything runs locally over stdio: the bot token, backup files, restore plans, and the server process never leave the operator's machine. Mutations require explicit confirmation, and backups are validated for size, depth, structure, symlinks, and guild identity before planning or restore. Restore stops truthfully on failure and retains the pre-restore backup ID on every error path. Report vulnerabilities privately through [`SECURITY.md`](SECURITY.md).

## Troubleshooting

### The server exits because `DISCORD_TOKEN` is missing or invalid

Set the bot token in the process environment or in `.env.local`. A value that looks like an Application Public Key is rejected with an explicit message: use the Bot Token, not the Application ID, Public Key, or OAuth2 client secret.

### Message content comes back empty

Message-content tools need both `ENABLE_MESSAGE_CONTENT=true` and the Message Content Intent enabled in the Discord Developer Portal. Without both, Discord can return empty `content`, `embeds`, and `attachments`. Restart the server after changing either side.

### A mutation is rejected before it reaches Discord

Mutating tools require `confirm: true` and a non-empty `reason`. High-impact tools also require a `backupId` from the same guild, or an explicit `allowWithoutBackup: true` acknowledgement. Check the [guard matrix](docs/tools.md#guard-matrix) before retrying.

### Channels are missing from a backup or channel list

The bot can only back up channels it can view. Discord omits channels the bot cannot view and can return obfuscated channel objects. Backups record this in `coverage.channels` and warn when coverage is incomplete. Grant `VIEW_CHANNEL` where channels matter and treat `complete: false` as a partial rollback point. See [channel coverage and obfuscation](docs/safety-and-backups.md#channel-coverage-and-obfuscation).

### Restore reports skipped or lossy operations

Discord cannot recreate original IDs, message or audit-log history, invite codes, webhook tokens, managed integrations, or every community and discovery setting. Review the plan's `planHash` and its `NOT_RESTORED` warnings before retrying. See [restore limits](docs/safety-and-backups.md#restore-limits).

## Development

Requirements: Node.js 24 or newer and npm from the lockfile.

```bash
git clone https://github.com/TheStreamCode/discord-management-mcp.git
cd discord-management-mcp
npm ci
npm run preflight
npm run verify:mcp
npm run pack:check
```

`npm run preflight` runs lint, type check, tests, and the build. `npm run verify:mcp` checks the advertised MCP surface without calling Discord; tests use mocks only. See [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`AGENTS.md`](AGENTS.md).

## Support

See [`SUPPORT.md`](SUPPORT.md). Use GitHub Issues for reproducible bugs and feature proposals, and report vulnerabilities privately through GitHub Security Advisories.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md). Pull requests must pass the required CI checks.

## License

MIT, see [`LICENSE`](LICENSE). Copyright (c) 2026 Michael Gasperini (Mikesoft).

Discord is a trademark of Discord Inc. See [`TRADEMARKS.md`](TRADEMARKS.md) and [`NOTICE`](NOTICE) for third-party marks and the applicable Discord terms and policies.

---

Maintained by [Michael Gasperini (Mikesoft)](https://mikesoft.it).
If this project is useful to you, consider [sponsoring its maintenance](https://github.com/sponsors/TheStreamCode).
