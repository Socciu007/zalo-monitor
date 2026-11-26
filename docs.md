# 2026-11-26 Prompt 统计

本文档统计 **2026-11-26** 当天由人类用户发出的 prompt（不含工具调用结果、不含系统自动注入的 system-reminder / task-notification、不含 skill 加载文本）。结构：第 1 部分按时间排列，第 2 部分逐条展开。

## 统计口径

| 项目 | 说明 |
|---|---|
| 统计日期 | 2026-11-26 |
| 数据来源 | Claude Code 会话记录 `~/.claude/projects/*/*.jsonl` |
| 时间基准 | 本机时区 `Asia/Shanghai`（UTC+8）。原始记录为 UTC，表中同时给出本地时间 |
| 覆盖会话 | 全部 10 个项目目录。当日有 prompt 的仅 2 个：`e--projectVN-zalo-monitor`（5 条）、`e--projectVN-Auto-operator`（2 条）；其余 8 个项目当日无 prompt |
| 计入范围 | 主会话（`isSidechain: false`）中 `promptSource == "sdk"` 的文本块，以及 `AskUserQuestion` 工具返回的「用户作答」记录 |
| 排除范围 | `tool_result` 块、`<system-reminder>` / `<task-notification>` 系统注入、`<ide_opened_file>` / `<ide_selection>` IDE 上下文、skill 加载文本、子代理（sidechain）内部的轮次 |
| prompt 总数 | **7** 条（当日无选项作答） |
| 编号规则 | `R-xx` = 当前项目（zalo-monitor）；`S-xx` = 其它项目（session） |
| 语言 | 全文中文；**原文引用块保持逐字原样**（用户实际发出的越南语原文，不翻译，以便核对） |

> 📌 前两天的统计（2026-11-24、2026-11-25，共 29 条）曾在 `docs.md` 中，已由提交 `67c912e`（`chore: clean file`，2026-11-26 10:26）整体删除。如需取回：`git show 8a5f797:docs.md > docs.md`

---

## 第 1 部分：Prompt 时间表

### 1.1 会话 `e--projectVN-zalo-monitor`（当前项目，session `d9da32eb`）

| # | 本地时间 (UTC+8) | UTC | 类型 | Prompt 摘要 |
|---|---|---|---|---|
| R-01 | 14:28:05 | 06:28:05Z | 自由文本 | 问能不能把自定义插件直接 git clone 进 openclaw，并要求写进 `deploy-linux.md` |
| R-02 | 14:47:27 | 06:47:27Z | 自由文本 | 复核安装流程是否漏了 `openclaw plugins install --link` 这一步 |
| R-03 | 15:50:42 | 07:50:42Z | 自由文本 | 统计 2026-11-26 当天的 prompt 到 `docs.md` |
| R-04 | 17:43:20 | 09:43:20Z | 自由文本 | 重新统计一次，并把全文尽量改成中文 |
| R-05 | 17:56:25 | 09:56:25Z | 自由文本 | 把其它项目的 session 当天的 prompt 也一并汇总进来 |

### 1.2 会话 `e--projectVN-Auto-operator`（session `29e8e62f`）

| # | 本地时间 (UTC+8) | UTC | 类型 | Prompt 摘要 |
|---|---|---|---|---|
| S-01 | 17:13:13 | 09:13:13Z | 自由文本 | 把 cType 相同的 container 归并进同一个数组，并按分组输出一行（type + 数量），不同 cType 则新增一行 |
| S-02 | 17:39:07 | 09:39:07Z | 自由文本 | 分组条件改为 cType 与 containnerMark 都要相同，并把 containnerMark 的 True/False 填进图上的框 |

### 1.3 时间分布（全部 7 条）

| 时段 | 条数 | 来源 |
|---|---|---|
| 14:00–15:00 | 2 | zalo-monitor 2（部署方式选择 + 复核安装步骤） |
| 15:00–16:00 | 1 | zalo-monitor 1（生成当日 prompt 日志） |
| 16:00–17:00 | 0 | — |
| 17:00–18:00 | 4 | Auto-operator 2（container 分组逻辑）、zalo-monitor 2（重统计 + 跨项目汇总） |

---

## 第 2 部分：逐条明细

### 2.1 会话 `e--projectVN-zalo-monitor`

---

#### R-01 · 14:28:05 · 自由文本

**原文（逐字引用，不翻译）**

```
nên git clone plugin custom vào trong openclaw luôn không? nếu được thì hãy cho tôi cách hướng dẫn điều đó trong deploy-linux.md
```

**中文翻译**

> 要不要干脆把自定义插件 git clone 进 openclaw 里？如果可以，就把这种做法的指引写进 `deploy-linux.md`。

**处理与结果**

- 没有凭印象回答，而是去读宿主（openclaw）的插件发现代码：
  - `discovery-*.js` 中 `roots.global = path.join(resolveConfigDir(env), "extensions")` —— 即 `~/.openclaw/extensions/`，这是**官方的插件发现根目录**；
  - `discoverInDirectory()` 会把该目录下**每个子目录**当作一个候选插件扫描；`recurseDirectories` 在整个构建里从未被置为 `true`，因此规则是「一层子目录 = 一个插件」；
  - 而 `~/.openclaw/npm/projects/`（截图里的 `openclaw-zalouser-23f4f34fca/` 等）是 openclaw **自己管理**的 npm 安装区：这些目录名会进入 `installedPluginDirKeys`，在扫描 `extensions/` 时被**主动跳过**以免重复计数，并且可能在升级时被清理。
- 结论：**可以 clone 进 openclaw，但位置是 `~/.openclaw/extensions/`，绝不能是 `npm/projects/`。**
- 改写 `docs/deploy-linux.md`：新增 §3.1（clone 进 extensions，自动发现）、§3.2（clone 进 `/opt` 再 link）、§3.4（vendored channel 必须与宿主同版本，附实测矩阵）、§9.2（`npm/projects` 是托管区）、§9.3（多会话并发导致 Node 版本被换掉），并同步 §0 与 §10 的对照表。提交 `b86cf06`。

---

#### R-02 · 14:47:27 · 自由文本

**原文（逐字引用，不翻译）**

```
xem lại có thiếu bước này không openclaw plugins install --link ...   # (4) link plugin vào openclaw
```

**中文翻译**

> 回头看一下是不是漏了这一步：`openclaw plugins install --link ...`（第 4 步：把插件 link 进 openclaw）。

**处理与结果**

- 这次不只读代码，而是**把两个版本的宿主都真的 boot 起来**验证：
  - 2026.5.28（宿主全局安装）与 2026.6.6（隔离前缀安装），插件都放在 `extensions/` 下；
  - **不带 `--link`** → 插件照样加载：`http server listening (1 plugin: zalo-monitor)`。因此 `--link` **在功能上并非必需**；
  - 但宿主会打印两条告警：
    ```
    plugins.allow is empty; discovered non-bundled plugins may auto-load: zalo-monitor
    zalo-monitor: loaded without install/load-path provenance; treat as untracked
    local code and pin trust via plugins.allow or install records
    ```
    加上 `plugins.allow: ["zalo-monitor"]` 后两条都消失（实测只剩 `1 plugin: zalo-monitor`）。⚠️ 但 `plugins.allow` 是**全局**白名单——不在名单里的插件一律不加载（包括其它 provider 插件），所以服务器上若还用到别的插件，要么列全，要么接受这条告警；
  - **两种做法互斥**：对已在 `extensions/` 里的路径执行 `--link` 会被拒（`plugin already exists: … (delete it first)`），而 `--force` 与 `--link` 不能同用（`--force is not supported with --link`）；
  - **最关键的一点（原先文档里顺序写错了）**：`npm run link:host-sdk` 造出的 `node_modules/openclaw` 软链**指向安装根目录之外**，而 openclaw 在 install 时会跑代码安全扫描，于是直接拦下：
    ```
    Plugin "zalo-monitor" installation blocked: code safety scan failed
    (Error: manifest dependency scan found node_modules symlink target outside
    install root at node_modules\openclaw)
    ```
    没有开关可以绕过（`--dangerously-force-unsafe-install` 已是废弃的 no-op）。因此 **`plugins install --link` 必须跑在 `npm run link:host-sdk` 之前**。调换顺序后安装成功，且软链在运行时存在完全正常（扫描只在 install 时跑一次）。
- 改写 `docs/deploy-linux.md` §3.1 / §3.2（补上告警与正确顺序）、§3.4（补回矩阵第 4 行）、新增 §3.5「已验证汇总表」，并更新 §10。提交 `0f0c6c0`。

---

#### R-03 · 15:50:42 · 自由文本

**原文（逐字引用，不翻译）**

```
thống kê các prompt ngày 26-11-2026 vào file docs.md
```

**中文翻译**

> 把 2026-11-26 当天的 prompt 统计到 `docs.md` 文件里。

**处理与结果**

- 从 `~/.claude/projects/*/*.jsonl` 提取当日人类 prompt：主会话 + `promptSource == "sdk"` + `AskUserQuestion` 作答，排除 tool_result、system-reminder、IDE 上下文与 skill 文本；
- 当时的提取只覆盖了当前项目会话，得到 **3** 条；另两个项目会话（`ebvn-server`、`ebcrm-foreground`）当日无 prompt；
- 产出的 `docs.md` 随后被提交 `67c912e`（`chore: clean file`）整体删除。

---

#### R-04 · 17:43:20 · 自由文本

**原文（逐字引用，不翻译）**

```
hãy thông kê lại lần nữa, và chuyển hết về tiếng trung nếu có thể
```

**中文翻译**

> 请重新统计一次，并且尽量把全文都改成中文。

**处理与结果**

- 重新从 transcript 提取当日 prompt：条数由 3 增至 **4**（本条即新增的第 4 条），其余条目内容与时间戳与前一次提取完全一致；
- 重写整份 `docs.md`，统一为中文：表头、统计口径、第 1 部分表格与时间分布、第 2 部分各条的「处理与结果」、附录全部改为中文表述；
- **原文引用块保持越南语逐字原样**——那是用户实际发出的文本，翻译后就失去核对价值；每条仍配「中文翻译」小节；
- 用脚本校验（跳过引用块）：文档正文里已无残留越南语。提交 `a8f6d3d`。

---

#### R-05 · 17:56:25 · 自由文本

**原文（逐字引用，不翻译）**

```
tổng hợp các prompt từ session khác của dự án khác hôm nay nữa được không
```

**中文翻译**

> 把其它项目的 session 里当天的 prompt 也一并汇总进来，可以吗？

**处理与结果**

- 把扫描范围从「当前项目」扩大到 `~/.claude/projects/` 下的**全部 10 个项目目录**，逐个解析当天的 session；
- 结果：当日共有 **7** 条 prompt —— 当前项目 `zalo-monitor` 5 条（R-01…R-05），以及另一个项目 `Auto-operator` 的 2 条（S-01、S-02）；其余 8 个项目（`eb-background`、`eb-server`、`ebcrm-foreground`、`ebvn-server`、`electron-scrape-fb`、`manifest-huagang`、`wechat-bot`、`zalo-transport-monitor`）当日无 prompt；
- `docs.md` 相应改为两日多会话合集：新增 §1.2（Auto-operator 会话表）与 §2.2（对应明细），并把统计口径里的「覆盖会话」与「prompt 总数」更新为全量口径。

---

### 2.2 会话 `e--projectVN-Auto-operator`（其它项目）

#### S-01 · 17:13:13 · 自由文本

**原文（逐字引用，不翻译）**

```
nhóm các container có cùng một cType vào cùng 1 mảng, thêm giúp tôi nếu những container nào cùng cType thì nhập vào một hàng có thông tin type và sô lượng là độ dài nhóm cùng cType nếu có  cType khác thì nhập thêm hàng mới bằng [onclick="NewShipContainer('form0');"]
```

**中文翻译**

> 把 cType 相同的 container 归到同一个数组里，帮我加上：如果若干 container 的 cType 相同，就填成一行，带上 type 信息和数量（数量就是同 cType 分组的长度）；如果有不同的 cType，就用 `[onclick="NewShipContainer('form0');"]` 再加一行。

**处理与结果**

- 属于另一个项目（`Auto-operator`）的会话，内容是货代订舱表单里按 `cType` 归并 container 的逻辑，与本插件开发无技术关联；
- 此处仅按「当天全部 prompt」的口径登记与翻译。

---

#### S-02 · 17:39:07 · 自由文本

**原文（逐字引用，不翻译）**

```
vừa cùng cType vừa cùng cả containnerMark, lấy cả containnerMark, nếu containnerMark === true ? "True":"False" để nhập vào ô trên ảnh
```

**中文翻译**

> 既要 cType 相同，也要 containnerMark 相同；把 containnerMark 也一起取出来，如果是 `containnerMark === true` 就填 `"True"`，否则填 `"False"`，填到图上那个框里。

**处理与结果**

- 同上，属另一个项目（`Auto-operator`）会话；是对 S-01 分组条件的收紧（cType + containnerMark 双重判等）与展示字段的补充。

---

## 附录一：2026-11-26 已验证的技术结论

### 1. `plugins install --link` 并非必需，但操作顺序是必需的

| 方式 | 代码位置 | `--link` | `plugins.allow` | 运行时的告警 |
|---|---|---|---|---|
| 方式 A | `~/.openclaw/extensions/zalo-monitor` | 不需要（且**不能**用，会报 `plugin already exists`） | 需要；否则会有 "untracked local code" 告警 | 设了 allowlist 就没有 |
| 方式 B | `/opt/zalo-monitor` | 需要，且必须跑在 `npm run link:host-sdk` **之前** | 不需要 | 没有 |

### 2. 方式 A 与方式 B 互斥

- 对已在 `extensions/` 里的路径执行 `--link` → `plugin already exists: … (delete it first)`
- `--force` 与 `--link` 不能同用 → `--force is not supported with --link`

### 3. 正确顺序（已通过真实 boot 验证）

```bash
npm ci --legacy-peer-deps
npm run build
openclaw plugins install --link <path>   # ← 在前，此时还没有 SDK 软链
npm run link:host-sdk                     # ← 在后
openclaw gateway restart
```

顺序颠倒会被安全扫描拦下：`installation blocked: code safety scan failed (… node_modules symlink target outside install root)`。

### 4. `~/.openclaw/npm/projects/` 不能作为 clone 目标

那是 openclaw 为 npm 安装插件**自行管理**的区域：其中的目录名会在扫描 `extensions/` 时被跳过（防止重复计数），并且可能在升级时被清理。请使用 `~/.openclaw/extensions/` 或 `/opt/`。

---

## 附录二：2026-11-26 产出物索引

| 产出 | 路径 / 提交 |
|---|---|
| Linux 部署指南：新增 clone 进 openclaw 的安装路径 | `docs/deploy-linux.md`（`b86cf06`） |
| Linux 部署指南：补充 link 顺序与信任告警 | `docs/deploy-linux.md`（`0f0c6c0`） |
| 本 prompt 日志（2026-11-26，全中文，含全部 10 个项目） | `docs.md` |
