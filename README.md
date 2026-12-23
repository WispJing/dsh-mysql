# dsh-mysql

**让 DeepSeek Harness 里的 Agent 在明确边界内使用 MySQL。**

在设置页管理连接，在输入栏旁为每个会话选择数据源，让 Agent 查看表结构、读取数据、写入行，或在明确授权后执行结构变更。

中文 | [English](README.en.md)

`dsh-mysql` 是 [DeepSeek Harness（DSH）](https://github.com/deepseek-ai/deepseek-harness) 的 profile bundle。它会添加 MySQL 连接管理页、会话级数据源选择器，并向所有 Agent 预设全局注册四个数据库工具，无需修改预设。

> **数据边界：**连接配置和密码保存在本机 DSH 存储中。Agent 调用数据库工具时，表结构、查询结果与工具参数会作为普通工具结果发送给配置的模型服务商。

## 功能

- **多连接管理**：在一个 DSH 中保存开发、测试、生产等多个 MySQL 连接，分别配置默认库、可读表和权限。
- **会话级多选**：每个会话独立选择零个、一个或多个数据源，互不影响。多选时每次工具调用必须指定一个 `connectionId`，查询不会广播或合并到多个数据源。
- **会话级总开关**：在每个会话的选择面板右上角，可以临时关闭该会话的全部 MySQL 工具，Agent 将看不到这些工具。再次开启即可恢复；开关状态会持久化，子 Agent 跟随父会话。
- **新会话默认值**：设置页可控制新会话是否默认启用 MySQL 工具，并可把某个连接设为新会话默认数据源。未设置默认数据源时，只有一个连接会自动选中；配置了多个连接时初始为空。
- **默认只读**：行写权限与结构变更权限是相互独立的连接开关，均默认关闭，并各自需要确认风险。
- **先看结构再查询**：`mysql_tables` 返回列名、类型、可空性、键与注释，帮助 Agent 避免猜测字段。
- **不修改预设**：工具由 profile bundle 全局注册；会话上下文会动态列出已选数据源及其权限。
- **凭据不下发浏览器**：浏览器只接收包含 `hasPassword` 的安全视图，不会收到已保存的密码。

## 安装

需要带 **Web profile** 的 DSH 和 **Node.js 20 或更高版本**。当前包声明的 DSH 兼容范围是 `>=0.2.0-rc.2 <=0.4.0`；DSH 0.1.x 无法加载 0.2.0 及之后的插件版本，请使用插件 0.1.11。

从 GitHub 安装当前仓库：

```powershell
dsh plugin --profile web add github:WispJing/dsh-mysql
```

如果 npm 上的对应版本已发布，也可以执行：

```powershell
dsh plugin --profile web add dsh-mysql
```

安装后重启 `dsh web`。确认 bundle 已进入 profile：

```powershell
dsh --profile web --dump-config | findstr dsh-mysql
```

本地开发时，建议先安装到独立的测试 profile，避免影响日常环境：

```powershell
dsh plugin --profile demo add D:\path\to\dsh-mysql
dsh --profile demo --dump-config
```

卸载：

```powershell
dsh plugin --profile web remove dsh-mysql
```

## 快速开始

1. 打开 **设置 → MySQL 数据库**，点击 **添加连接**。填写主机、端口、用户名、密码和默认数据库；按需设置可读表白名单、行写入权限或结构变更权限。先点 **测试连接**，通过后保存。
2. 打开会话，点击输入栏左侧的 **数据库** 按钮，为当前会话勾选一个或多个数据源。面板右上角有本会话的工具总开关；设置页的 **设为默认** 可指定新会话的默认数据源。
3. 直接向 Agent 提问。可以要求它先调用 `mysql_tables` 确认结构，再用 `mysql_query` 查询。只有显式开启权限后，才能使用 `mysql_execute` 或 `mysql_ddl`。

会话的启用/停用状态会持久化；会话内具体选中了哪些数据源属于运行时状态，DSH 重启后会按新会话默认规则重新初始化。子 Agent 创建时会继承父会话当前的启用状态和数据源选择。

## 数据库工具

| 工具 | 用途 | 权限与边界 |
| --- | --- | --- |
| `mysql_tables` | 列出已选数据源默认库中的表结构；可选 `table` 做不区分大小写的过滤。 | 结果始终遵守该连接的表白名单。 |
| `mysql_query` | 执行一条只读 `SELECT`、`SHOW`、`DESCRIBE`/`DESC` 或 `EXPLAIN`；支持用 `?` 传入位置参数。 | 仅读取；拒绝多语句；校验表白名单；最多返回 2000 行并标记 `truncated`。 |
| `mysql_execute` | 执行一条 `INSERT`、`UPDATE` 或 `DELETE`；支持用 `?` 传入位置参数。 | 需要目标连接开启 `allowWrite`；拒绝 DDL、事务/控制语句、多语句及其他类型。 |
| `mysql_ddl` | 对表、视图或索引执行一条 `CREATE`、`ALTER`、`DROP`、`RENAME` 或 `TRUNCATE`。 | 需要目标连接独立开启 `allowDdl`；目标必须在默认库内并遵守表白名单；账号/权限语句、库级 DDL 与多语句永久拒绝。 |

多选数据源时，每次工具调用都必须传入一个已选连接的 `connectionId`；只选一个时可省略。`mysql_ddl` 新建对象不需要预先加入白名单，但随后要用现有工具读写新对象时，应先把它加入该连接的白名单。

一个只读请求示例：

```text
请先用 mysql_tables 查看当前数据源的表结构，再用 mysql_query 回答我的问题。不要修改任何数据。
```

允许行写入后，可以这样要求 Agent：

```text
请先确认目标表结构，然后只更新 id=42 的标题，并在完成后返回受影响行数。不要执行其它写入。
```

开启结构变更并确认风险后，可以这样要求：

```text
请先用 mysql_tables 确认当前结构，再为当前连接的默认库创建表 agent_notes（自增 id、title、created_at）。展示 CREATE TABLE SQL，然后通过 mysql_ddl 执行；不要修改其他表。
```

多数据源路由示例：

```text
请分别检查当前已选的两个数据源。对每个数据源先调用 mysql_tables，再执行：
SELECT @@port AS server_port, DATABASE() AS database_name, VERSION() AS server_version
每次调用只传入一个已选的 connectionId，给每条结果标注数据源，禁止广播或合并结果。
```

## 截图

以下截图来自真实 DSH Web 页面。示例中的连接名与账号名不是真实凭据，截图不展示密码。

| 配置连接 | 选择会话数据源 |
| --- | --- |
| ![MySQL 设置页](assets/settings.png) | ![会话级数据库连接选择器](assets/conversation-picker.png) |
| ![添加 MySQL 连接表单](assets/settings-add-form.png) | ![会话上下文中的已选连接](assets/conversation-context.png) |

<details>
<summary>更多截图</summary>

未选择连接时的输入栏：

![未选择数据库连接的输入栏](assets/conversation-no-connection.png)

Agent 执行只读查询后的工具结果：

![MySQL 查询结果](assets/conversation-query.png)

</details>

## 安全与权限

工具限制是辅助防线，**不能替代数据库账号本身的权限**。建议为 Agent 创建专用账号；只读场景优先使用仅有 `SELECT` 权限的账号。

| 防护项 | 实际行为 |
| --- | --- |
| 语句类型 | 按工具分别只接受读取语句、`INSERT`/`UPDATE`/`DELETE`，或受支持的表/视图/索引结构变更。 |
| 多语句 | 拒绝一次执行多条 SQL；事务管理与控制语句同样被拒绝。 |
| 行写权限 | `mysql_execute` 要求目标连接的 `allowWrite` 已开启；默认关闭并需风险确认。 |
| 结构变更权限 | `mysql_ddl` 要求目标连接的 `allowDdl` 已开启；默认关闭，需单独确认。 |
| 表范围 | 校验识别出的表引用；非空白名单限制读取和写入的可达表。 |
| 数据库边界 | DDL 目标只能位于该连接的默认库；显式库名前缀必须匹配默认库。 |
| 结果大小 | 序列化结果最多返回 2000 行，发生截断时返回 `truncated: true`。 |
| 凭据暴露 | 浏览器只拿到 `hasPassword` 等安全字段；密码不会出现在连接视图和工具错误中。 |

密码以**明文**保存在 `$DSH_HOME/storages/dsh-mysql/connections.json`，请用操作系统文件权限保护，不要提交或分享该文件。其他本机状态文件也位于 `$DSH_HOME/storages/dsh-mysql/`。

## 已知限制

- 表白名单是轻量级词法检查，不是完整的 MySQL 解析器。例如 `DESCRIBE t`、`SHOW CREATE TABLE t` 不使用常见的表引用关键字，不能只依赖白名单隔离；数据库账号授权仍是最终边界。
- `mysql_tables` 只查询 `DATABASE()` 指向的默认库，不会自动枚举其他数据库。未配置默认库时结果可能为空。
- 2000 行限制作用于数据库结果**获取完成后的 JSON 响应**，不是服务端扫描上限。
- `mysql_execute` 不提供事务管理或逐次确认；`mysql_ddl` 也没有逐次审批，只通过连接授权、白名单与默认库边界约束。请使用权限最小化的数据库账号。
- 连接配置面向 TCP（主机与端口），界面没有 SSL/TLS、Unix socket/命名管道或字符集选项。
- `mysql_query` 会为未自带优化器提示的 `SELECT` 注入 `MAX_EXECUTION_TIME` 提示（15 秒）。它仅适用于支持该提示的 MySQL 版本（MySQL 5.7.8+），MariaDB 等兼容实现可能不生效；`SHOW`、`DESCRIBE`、`EXPLAIN` 不会注入。
- 会话的具体数据源选择仅在运行时内存中保存。DSH 重启后，恢复的是新会话启用默认值、默认数据源以及各会话持久化的开关状态。

## 工作原理

```text
输入栏 / 设置页
        │  浏览器槽位 + Typert RPC（remote.mysql.*）
        ▼
Host mysql 服务
        │  会话级选择 + 懒加载 mysql2 连接池
        ├── 本机存储：$DSH_HOME/storages/dsh-mysql/
        └── systemPrompt.context：已选数据源及其权限
```

- **Host（`lib/index.js`）**：注册四个模型工具，管理懒加载连接池，保存连接与会话开关，维护每个会话的已选数据源集合，并提供 `mysql` 服务。
- **Typert 清单（`lib/typert.host.js`）**：通过 `remote.mysql.*` 暴露连接增删改查、测试、选择、默认设置和表列表等严格类型 RPC 方法。
- **浏览器端（`lib/client.js`）**：注册 `conversation.input.left` 数据库控件与 `settings.section` 连接管理页，界面沿用 DSH 的 `--dsw-*` 主题令牌。
- **动态上下文**：已选数据源及其各自权限通过 `systemPrompt.context` 追加，不重写稳定的系统提示词前缀。

从预设内嵌的 MySQL 工具迁移时，安装本插件，并从预设的 `agent.cordis.yml` 删除旧 MySQL 工具行与连接配置；工具名保持不变。重启 `dsh web` 后，在 **设置 → MySQL 数据库** 重新创建连接即可。

## 常见问题

<details>
<summary><b>输入栏没有出现数据库按钮</b></summary>

确认插件安装在启动 `dsh web` 所用的同一个 profile，安装或更新后重启 Web 进程，再用 `dsh --profile web --dump-config | findstr dsh-mysql` 检查。

</details>

<details>
<summary><b>Agent 说没有可用的 MySQL 连接</b></summary>

先在 **设置 → MySQL 数据库** 保存连接，再打开该会话的数据库面板，确认右上角总开关已开启且至少勾选了一个数据源。如果该会话选择的新会话默认是关闭的，请在该面板重新开启。

</details>

<details>
<summary><b>测试连接失败</b></summary>

检查主机、端口、账号密码、默认库与网络连通性。连接由 DSH Host 发起，不是浏览器。启动诊断日志位于 `$DSH_HOME/storages/dsh-mysql/boot.log`。

</details>

<details>
<summary><b>表结构列表为空</b></summary>

在连接表单中设置默认数据库。`mysql_tables` 只查询 `table_schema = DATABASE()`，不会遍历其他库；如果配置了非空白名单，也只会返回白名单中的表。

</details>

<details>
<summary><b>写操作、DDL 或查询被拒绝</b></summary>

读取使用 `mysql_query`；行写使用已开启 `allowWrite` 的 `mysql_execute`；结构变更使用已单独开启并确认 `allowDdl` 的 `mysql_ddl`。确认 SQL 只有一条、目标表在范围内、DDL 目标位于默认库。被拒绝后不要绕过工具限制，应检查连接配置和数据库授权。

</details>

<details>
<summary><b>浏览器能看到密码吗？</b></summary>

不能。浏览器端只收到包含 `hasPassword` 的安全视图，但本机 `connections.json` 中仍为明文保存，请保护好该文件与 DSH 运行账号。

</details>

## 开发与验证

逐个检查 JavaScript 文件，再运行测试并打包本地构件：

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

仓库还提供隔离的 DSH 验收脚本；它们使用一次性 `DSH_HOME`、profile 与端口，不会改动现有的 `dsh web` 实例：

```powershell
pwsh -NoProfile -File scripts\dsh02-headless-smoke.ps1   # Host 组合、Typert loader、工具注册
pwsh -NoProfile -File scripts\dsh02-web-smoke.ps1        # 客户端加载、槽位渲染与真实无头浏览器
pwsh -NoProfile -File scripts\dsh02-web-smoke.ps1 -RpcProbe   # 额外走通真实 UI 驱动的 RPC 检查
```

发布时请同步更新 `package.json` 的版本号、`scripts/install.ps1` 中的 `$Rev`、本文档与英文文档中的安装说明，以及发生截图变化时的 `screenshots.json`。**包版本与支持的 DSH 范围必须一起变更**，尤其当 Typert codec 等运行时契约发生变化时。

## 许可证

本项目采用 **GNU Affero General Public License v3.0 only**（SPDX：`AGPL-3.0-only`）。完整条款见 [LICENSE](LICENSE)，第三方依赖的许可说明见 [NOTICE](NOTICE)。

源码仓库：<https://github.com/WispJing/dsh-mysql>。

分发修改版，或通过网络向用户提供修改后的版本时，需要按 AGPL-3.0（尤其是第 13 条）履行对应源码提供义务。本项目与 DeepSeek 无关联；安装插件会在本机运行第三方代码，请在使用前审阅源码。
