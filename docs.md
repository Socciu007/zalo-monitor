# 2026-11-26 Prompt 统计

本文档统计 **2026-11-26** 当天由人类用户发出的 prompt（不含工具调用结果、不含系统自动注入的 system-reminder / task-notification、不含 skill 加载文本）。结构：第 1 部分按时间排列，第 2 部分逐条展开。

| 项目 | 说明 |
|---|---|
| 统计日期 | 2026-11-26 |
| 数据来源 | Claude Code 会话记录 `~/.claude/projects/*/*.jsonl` |
| 时间基准 | 本机时区 `Asia/Shanghai`（UTC+8）。原始记录为 UTC，文中同时给出本地时间 |
| 覆盖会话 | `e--projectVN-zalo-monitor`（当前项目）——当天另两个项目会话无 prompt |
| 统计口径 | 主会话（`isSidechain: false`）中 `promptSource == "sdk"` 的文本块，以及 `AskUserQuestion` 工具返回的「用户作答」记录 |
| 排除项 | `tool_result` 块、`<system-reminder>` / `<task-notification>` 系统注入、`<ide_opened_file>` / `<ide_selection>` IDE 上下文、skill 加载文本、子代理（sidechain）内部的轮次 |
| prompt 总数 | **3** 条（当日无选项作答） |

> 📌 前两天的统计（2026-11-24、2026-11-25，共 29 条）曾在 `docs.md` 中，已由提交 `67c912e`（`chore: clean file`，2026-11-26 10:26）整体删除。如需取回：
> `git show 8a5f797:docs.md > docs.md`

---

## 第 1 部分：Prompt 时间表

### 1.1 会话 `e--projectVN-zalo-monitor`（当前项目，session `d9da32eb`）

| # | 本地时间 (UTC+8) | UTC | 类型 | Prompt 摘要 |
|---|---|---|---|---|
| R-01 | 14:28:05 | 06:28:05Z | 自由文本 | 问能不能把插件直接 git clone 进 openclaw，并要写进 deploy-linux.md |
| R-02 | 14:47:27 | 06:47:27Z | 自由文本 | 复核是否漏了 `openclaw plugins install --link` 这一步 |
| R-03 | 15:50:42 | 07:50:42Z | 自由文本 | 统计 26-11-2026 当天的 prompt 到 docs.md |

### 1.2 时间分布

| 时段 | 条数 | 说明 |
|---|---|---|
| 14:00–15:00 | 2 | 部署方式的选择 + 复核安装步骤 |
| 15:00–16:00 | 1 | 本文档需求 |

---

## 第 2 部分：逐条明细

### R-01 · 14:28:05 · 自由文本

**原文（逐字）**

```
nên git clone plugin custom vào trong openclaw luôn không? nếu được thì hãy cho tôi cách hướng dẫn điều đó trong deploy-linux.md
```

**中文翻译**

> 要不要干脆把自定义插件 git clone 进 openclaw 里？如果可以，就把这种做法的指引写进 `deploy-linux.md`。

**处理与结果**

- 没有凭印象回答，而是去读宿主（openclaw）的插件发现代码：
  - `discovery-*.js` 里 `roots.global = path.join(resolveConfigDir(env), "extensions")` —— 也就是 `~/.openclaw/extensions/`，是**官方的插件发现根目录**；
  - `discoverInDirectory()` 会把该目录下**每个子目录**当作一个候选插件来扫；`recurseDirectories` 在整个构建里从未被置为 `true`，所以是「一层子目录 = 一个插件」；
  - 而 `~/.openclaw/npm/projects/`（截图里的 `openclaw-zalouser-23f4f34fca/` 等）是 openclaw **自己管理**的 npm 安装区：这些目录名会进入 `installedPluginDirKeys`，在扫描 `extensions/` 时被**主动跳过**以免重复计数，并且可能在升级时被清理。
- 结论：**可以 clone 进 openclaw，但位置是 `~/.openclaw/extensions/`，绝不能是 `npm/projects/`。**
- 随后改写 `docs/deploy-linux.md`：新增 §3.1（clone 进 extensions，自动发现）、§3.2（clone 进 `/opt` 再 link）、§3.4（vendored channel 必须与宿主同版本，附实测矩阵）、§9.2（`npm/projects` 是托管区）、§9.3（多会话并发导致 Node 版本被换掉），并同步 §0 与 §10 的对照表。提交 `b86cf06`。

---

### R-02 · 14:47:27 · 自由文本

**原文（逐字）**

```
xem lại có thiếu bước này không openclaw plugins install --link ...   # (4) link plugin vào openclaw
```

**中文翻译**

> 回头看一下是不是漏了这一步：`openclaw plugins install --link ...`（第 4 步：把插件 link 进 openclaw）。

**处理与结果**

- 这次不只读代码，而是**把两个版本的宿主都真的 boot 起来**验证：
  - 2026.5.28（宿主全局安装）与 2026.6.6（隔离前缀安装），插件都放在 `extensions/` 下。
  - **不带 `--link`** → 插件照样加载：`http server listening (1 plugin: zalo-monitor)`。所以 `--link` **不是功能上必需**的。
  - 但宿主会打印两条告警：
    ```
    plugins.allow is empty; discovered non-bundled plugins may auto-load: zalo-monitor
    zalo-monitor: loaded without install/load-path provenance; treat as untracked
    local code and pin trust via plugins.allow or install records
    ```
    加上 `plugins.allow: ["zalo-monitor"]` 后两条都消失（实测只剩 `1 plugin: zalo-monitor`）。⚠️ 但 `plugins.allow` 是**全局**白名单——不在名单里的插件一律不加载（包括别的 provider 插件），所以服务器上若还用了其它插件，要么列全，要么接受这条告警。
  - **两种做法互斥**：对已在 `extensions/` 里的路径执行 `--link` 会被拒（`plugin already exists: … (delete it first)`），而 `--force` 与 `--link` 不能同用（`--force is not supported with --link`）。
  - **最关键的一点（原本文档写错了顺序）**：`npm run link:host-sdk` 造出的 `node_modules/openclaw` 软链**指向安装根目录之外**，而 openclaw 在 install 时会跑代码安全扫描，于是直接拦下：
    ```
    Plugin "zalo-monitor" installation blocked: code safety scan failed
    (Error: manifest dependency scan found node_modules symlink target outside
    install root at node_modules\openclaw)
    ```
    没有开关可以绕过（`--dangerously-force-unsafe-install` 已是废弃的 no-op）。因此 **`plugins install --link` 必须跑在 `npm run link:host-sdk` 之前**。调换顺序后安装成功、软链在运行时存在也完全正常（扫描只在 install 时跑一次）。
- 改写 `docs/deploy-linux.md` §3.1 / §3.2（补上告警与正确顺序）、§3.4（补回矩阵第 4 行）、新增 §3.5「已验证汇总表」，并更新 §10。提交 `0f0c6c0`。

---

### R-03 · 15:50:42 · 自由文本

**原文（逐字）**

```
thống kê các prompt ngày 26-11-2026 vào file docs.md
```

**中文翻译**

> 把 2026-11-26 当天的 prompt 统计到 docs.md 文件里。

**处理与结果**

- 从 `~/.claude/projects/*/*.jsonl` 提取当日人类 prompt：主会话 + `promptSource == "sdk"` + `AskUserQuestion` 作答，排除 tool_result、system-reminder、IDE 上下文与 skill 文本。
- 当日仅 `zalo-monitor` 一个会话有 prompt，共 **3** 条；另外两个项目会话（`ebvn-server`、`ebcrm-foreground`）当日无 prompt。
- 本文件即为此产出。

---

## 附：2026-11-26 产出的关键结论

### 1. `plugins install --link` không bắt buộc — nhưng thứ tự thao tác thì bắt buộc

| Cách | Vị trí code | `--link` | `plugins.allow` | Cảnh báo lúc chạy |
|---|---|---|---|---|
| A | `~/.openclaw/extensions/zalo-monitor` | không (và không được dùng) | cần, nếu không sẽ có cảnh báo "untracked local code" | không, nếu đã đặt allowlist |
| B | `/opt/zalo-monitor` | **có** — chạy **trước** `npm run link:host-sdk` | không cần | không |

### 2. Cách A và B loại trừ nhau

- `--link` một path đã nằm trong `extensions/` → `plugin already exists: … (delete it first)`
- `--force` không dùng được với `--link` → `--force is not supported with --link`

### 3. Thứ tự đúng (đã kiểm chứng bằng cách boot thật)

```bash
npm ci --legacy-peer-deps
npm run build
openclaw plugins install --link <path>   # ← TRƯỚC, khi chưa có symlink SDK
npm run link:host-sdk                     # ← SAU
openclaw gateway restart
```

Đảo thứ tự sẽ bị safety scan chặn: `installation blocked: code safety scan failed (… node_modules symlink target outside install root)`.

### 4. `~/.openclaw/npm/projects/` không phải nơi để clone

Đó là khu vực openclaw quản lý cho plugin cài từ npm; tên thư mục con bị skip khi quét discovery và có thể bị prune khi cập nhật. Hãy dùng `~/.openclaw/extensions/` hoặc `/opt/`.

---

## 附：2026-11-26 产出物索引

| 产物 | 路径 / 提交 |
|---|---|
| Linux 部署指南：新增 clone-into-openclaw 路径 | `docs/deploy-linux.md`（`b86cf06`） |
| Linux 部署指南：补充 link 顺序与 trust 告警 | `docs/deploy-linux.md`（`0f0c6c0`） |
| 本 prompt 日志 | `docs.md` |
