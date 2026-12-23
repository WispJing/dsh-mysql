# dsh-mysql

**MySQL connections and guarded database tools for DeepSeek Harness.**

Configure connections in Settings, choose data sources for each conversation, and let your agent inspect schemas, read data, write rows, or make scoped schema changes within explicit permissions.

[中文](README.md) | English

`dsh-mysql` is a [DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness) profile bundle. It adds a MySQL connections page, a per-session data-source picker, and four guarded database tools available to every agent preset without editing any preset.

> **Data boundary:** connection settings and passwords stay in local DSH storage. When the agent uses a database tool, schemas, query results, and tool arguments are sent to the configured model provider as ordinary tool output.

## Features

- **Multiple connections:** keep separate development, staging, and production connections in one DSH profile, each with its own default database, table allowlist, and permissions.
- **Per-session multi-selection:** each conversation selects zero, one, or more sources independently. With multiple sources, every tool call must name one selected `connectionId`; queries are never broadcast or merged.
- **Per-session master switch:** the switch in the picker disables all MySQL tools for that conversation, so the agent no longer sees them. Re-enable it to restore access. Switch state persists across restarts, and child agents follow their parent.
- **Defaults for new conversations:** choose whether MySQL tools start enabled and, optionally, a default data source. Without a default source, a single configured connection is selected automatically while multiple connections start unselected.
- **Read-only by default:** row-write and schema-change permissions are separate per-connection opt-ins, both off by default and each requiring a risk acknowledgement.
- **Schema-first workflow:** `mysql_tables` returns column names, types, nullability, keys, and comments.
- **No preset edits:** tools are registered globally by the bundle, and the dynamic conversation context lists each selected source and its capabilities.
- **Credentials stay out of the browser:** the browser receives a safe connection view with `hasPassword`, never the stored password.

## Install

Requires DSH with the **Web profile** and **Node.js 20 or newer**. The package currently declares DSH compatibility `>=0.2.0-rc.2 <=0.4.0`. DSH 0.1.x cannot load plugin versions 0.2.0 and newer; use plugin 0.1.11 there.

Install from GitHub:

```powershell
dsh plugin --profile web add github:WispJing/dsh-mysql
```

If the matching release is available on npm:

```powershell
dsh plugin --profile web add dsh-mysql
```

Restart `dsh web` after installation. Verify that the bundle is in the profile:

```powershell
dsh --profile web --dump-config | findstr dsh-mysql
```

For local development, install the checkout into a separate test profile first:

```powershell
dsh plugin --profile demo add D:\path\to\dsh-mysql
dsh --profile demo --dump-config
```

Remove the plugin with:

```powershell
dsh plugin --profile web remove dsh-mysql
```

## Quick start

1. Open **Settings → MySQL 数据库**, click **添加连接**, and enter the host, port, username, password, and default database. Configure a table allowlist, row-write access, or schema-change access only when needed. Use **测试连接**, then save.
2. Open a conversation and click the **database** button beside the composer. Check one or more sources for this session. The picker's top-right switch controls all MySQL tools for the session; **设为默认** in Settings selects the default source for new conversations.
3. Ask a database question. The agent can call `mysql_tables` first, then `mysql_query` to read. `mysql_execute` and `mysql_ddl` are available only after their respective permissions are explicitly enabled.

A session's enabled/disabled state persists. Its concrete source selection is runtime-only and is reinitialized using the new-session defaults after a DSH restart. Child agents inherit their parent's current enabled state and selected sources.

## Database tools

| Tool | Purpose | Permissions and boundaries |
| --- | --- | --- |
| `mysql_tables` | Lists table schemas from a selected source's default database. Optional `table` filtering is case-insensitive. | Results always respect that connection's table allowlist. |
| `mysql_query` | Runs one read-only `SELECT`, `SHOW`, `DESCRIBE`/`DESC`, or `EXPLAIN`; supports positional `?` parameters. | Read-only; rejects multiple statements; applies the allowlist; returns at most 2,000 rows with a `truncated` flag. |
| `mysql_execute` | Runs one `INSERT`, `UPDATE`, or `DELETE`; supports positional `?` parameters. | Requires `allowWrite` on the target; rejects DDL, transaction/control statements, multiple statements, and other statement types. |
| `mysql_ddl` | Runs one `CREATE`, `ALTER`, `DROP`, `RENAME`, or `TRUNCATE` affecting tables, views, or indexes. | Requires the independent `allowDdl` opt-in; targets must be in the default database and respect the allowlist; account/privilege statements, database-level DDL, and multiple statements are always rejected. |

With multiple sources selected, every call must pass one selected `connectionId`; with exactly one selected source it may be omitted. Creating a new object with `mysql_ddl` does not require the new name to be on the allowlist, but add it to the allowlist before reading or writing that object with the other tools.

Example read-only request:

```text
Inspect the current source's schema with mysql_tables, then use mysql_query to answer my question. Do not modify any data.
```

After enabling row writes:

```text
Confirm the target table's schema, then update only the title for id=42 and return the affected-row count. Do not perform any other writes.
```

After enabling schema changes and acknowledging the risk:

```text
Inspect the current schema with mysql_tables, then create agent_notes (auto-increment id, title, created_at) in this connection's default database. Show the CREATE TABLE SQL and execute it with mysql_ddl. Do not alter other tables.
```

Multi-source routing example:

```text
Inspect both selected sources separately. For each source, call mysql_tables and then run:
SELECT @@port AS server_port, DATABASE() AS database_name, VERSION() AS server_version
Pass exactly one selected connectionId per call, label each result with its source, and never broadcast or merge results.
```

## Screenshots

These screenshots were captured from the real DSH Web UI. Connection and account names are illustrative; passwords are not shown.

| Connection settings | Per-session picker |
| --- | --- |
| ![MySQL settings page](assets/settings.png) | ![Per-session database picker](assets/conversation-picker.png) |
| ![Add MySQL connection form](assets/settings-add-form.png) | ![Selected sources in conversation context](assets/conversation-context.png) |

<details>
<summary>More screenshots</summary>

Composer with no selected connection:

![Composer without a selected connection](assets/conversation-no-connection.png)

Read-only tool result in the conversation:

![MySQL query result](assets/conversation-query.png)

</details>

## Security and permissions

Tool checks are defense in depth; **they do not replace database grants**. Use a dedicated MySQL account with the least privilege required. A `SELECT`-only account is recommended for read-only work.

| Guardrail | Actual behavior |
| --- | --- |
| Statement type | Each tool accepts only read statements, `INSERT`/`UPDATE`/`DELETE`, or the supported table/view/index schema changes. |
| Multiple statements | Multi-statement SQL is rejected; transaction and control statements are rejected too. |
| Row-write permission | `mysql_execute` requires `allowWrite`; off by default with a separate risk acknowledgement. |
| Schema-change permission | `mysql_ddl` requires `allowDdl`; off by default with its own acknowledgement. |
| Table scope | Table references are checked against the allowlist; a non-empty allowlist restricts readable and writable tables. |
| Database boundary | DDL targets must be in the connection's default database; explicit database qualifiers must match it. |
| Result size | Serialized results include at most 2,000 rows and report `truncated: true` when rows were omitted. |
| Credential exposure | The browser receives only safe fields such as `hasPassword`; passwords are omitted from connection views and tool errors. |

Passwords are stored as **plain text** in `$DSH_HOME/storages/dsh-mysql/connections.json`. Protect it with operating-system permissions and never commit or share it. Other local state files also live under `$DSH_HOME/storages/dsh-mysql/`.

## Known limitations

- The allowlist is a lightweight lexical check, not a full MySQL parser. Statements such as `DESCRIBE t` or `SHOW CREATE TABLE t` do not use the common table-reference keywords, so do not rely on the allowlist alone; database grants remain the final boundary.
- `mysql_tables` inspects only `DATABASE()` and does not enumerate other databases. Without a default database, its result can be empty.
- The 2,000-row cap applies to the JSON payload **after** the database result has been fetched; it is not a server-side scan limit.
- `mysql_execute` has no transaction management or per-call approval. `mysql_ddl` likewise has no per-call approval; it relies on the connection opt-in, allowlist, and default-database boundary. Use a narrowly scoped database account.
- Connection settings use TCP (host and port). The UI has no SSL/TLS, Unix socket/named pipe, or charset options.
- `mysql_query` injects a `MAX_EXECUTION_TIME` optimizer hint (15 seconds) into a `SELECT` that has no optimizer hint of its own. This targets MySQL versions supporting the hint (5.7.8+); MariaDB and other compatible implementations may handle it differently. `SHOW`, `DESCRIBE`, and `EXPLAIN` do not receive it.
- Concrete source selections are held in runtime memory. After a DSH restart, the persistent state is the new-session defaults, the default source, and each session's switch state.

## How it works

```text
Composer / Settings UI
        │  browser slot + Typert RPC (remote.mysql.*)
        ▼
Host mysql service
        │  per-session selection + lazy mysql2 pools
        ├── local storage: $DSH_HOME/storages/dsh-mysql/
        └── systemPrompt.context: selected sources and their permissions
```

- **Host (`lib/index.js`)** registers the four model tools, manages lazy pools, persists connections and session switches, tracks each session's selected source set, and provides the `mysql` service.
- **Typert manifest (`lib/typert.host.js`)** exposes strict typed RPC methods through `remote.mysql.*` for connection CRUD, testing, selection, defaults, and table listing.
- **Browser bundle (`lib/client.js`)** registers the `conversation.input.left` database control and the `settings.section` connections page, using DSH `--dsw-*` theme tokens.
- Selected sources and their individual capabilities are appended through `systemPrompt.context` without rewriting the stable cached system-prompt prefix.

To migrate from a preset-embedded MySQL tool, install this bundle and remove the old MySQL tool row and connection configuration from the preset's `agent.cordis.yml`; tool names stay the same. Restart `dsh web`, then recreate the connection in **Settings → MySQL 数据库**.

## Troubleshooting

<details>
<summary><b>The database button is missing</b></summary>

Make sure the plugin was installed into the profile that actually starts `dsh web`, restart the Web process after install or upgrade, and check `dsh --profile web --dump-config | findstr dsh-mysql`.

</details>

<details>
<summary><b>The agent reports that no MySQL connection is available</b></summary>

Save at least one connection in **Settings → MySQL 数据库**. Open that session's database panel and confirm the top-right master switch is on and at least one source is checked. If the new-session default is disabled for that conversation, re-enable it in the panel.

</details>

<details>
<summary><b>Connection tests fail</b></summary>

Check the host, port, credentials, default database, and network reachability. The DSH host makes the connection, not the browser. Startup diagnostics are written to `$DSH_HOME/storages/dsh-mysql/boot.log`.

</details>

<details>
<summary><b>The table list is empty</b></summary>

Set a default database in the connection form. `mysql_tables` queries only `table_schema = DATABASE()` and does not enumerate other databases. A non-empty allowlist also limits results to listed tables.

</details>

<details>
<summary><b>A read, write, or DDL statement was rejected</b></summary>

Use `mysql_query` for reads, `mysql_execute` with `allowWrite` for row writes, and `mysql_ddl` only with the independently enabled and acknowledged `allowDdl`. Ensure the SQL is a single statement, referenced tables are allowed, and DDL targets belong to the default database. Do not circumvent tool guards; review the connection settings and database grants instead.

</details>

<details>
<summary><b>Can the stored password be seen in the browser?</b></summary>

No. The browser receives only a safe view containing `hasPassword`. The password is still stored as plain text in the local `connections.json`, so protect that file and the DSH account.

</details>

## Development and verification

Syntax-check each JavaScript file, run the tests, and build a local package:

```powershell
Get-ChildItem lib\*.js | ForEach-Object { node --check $_.FullName }
node test\shared.test.mjs
node test\host-tools.test.mjs
node test\session-selection.test.mjs
node test\session-switch-persistence.test.mjs
node test\typert.test.mjs
node test\client-typert.test.mjs
pnpm pack
```

The repository also ships isolated DSH acceptance scripts. They use a throwaway `DSH_HOME`, a throwaway profile, and one-shot ports, and never modify an existing `dsh web` instance:

```powershell
pwsh -NoProfile -File scripts\dsh02-headless-smoke.ps1   # Host composition, Typert loader, tool registration
pwsh -NoProfile -File scripts\dsh02-web-smoke.ps1        # Client loading, slot rendering, real headless browser
pwsh -NoProfile -File scripts\dsh02-web-smoke.ps1 -RpcProbe   # ... plus UI-driven RPC checks
```

When releasing, update the version in `package.json`, `$Rev` in `scripts/install.ps1`, install instructions in both README files, and `screenshots.json` if screenshots change. **Move the package version and supported DSH range together**, especially when runtime contracts such as Typert codecs change.

## License

This project is licensed under the **GNU Affero General Public License v3.0 only** (SPDX: `AGPL-3.0-only`). See [LICENSE](LICENSE) for the full terms and [NOTICE](NOTICE) for third-party license information.

Source repository: <https://github.com/WispJing/dsh-mysql>.

Conveying modified versions, including making a modified version available for remote network interaction, requires providing the Corresponding Source as required by AGPL-3.0, particularly section 13. This project is not affiliated with DeepSeek. Installing the plugin runs third-party code on your machine; review the source before use.
