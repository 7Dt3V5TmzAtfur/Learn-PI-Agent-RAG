---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 789e14b4706465793b57d0a492c88907_d89cc0e6f70611f1b4df52540072b1e8
    ReservedCode1: lfjjv5DIil6Xs93iUSW7Un2s1quwICV4QG319g/TBs4tHXZ/DpJWh7XEtwggUEkIFGpNyItSP93Ot852c3fZjEY8csV7m/TK/dVi7gkMRr+0+402Hm19/a7YFYnu6pxyQ8D++pws2vGz9aViGXl8bro3BhTF8UubKOlkDcpkH5VB8YrSmnsBuPjKeDg=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 789e14b4706465793b57d0a492c88907_d89cc0e6f70611f1b4df52540072b1e8
    ReservedCode2: lfjjv5DIil6Xs93iUSW7Un2s1quwICV4QG319g/TBs4tHXZ/DpJWh7XEtwggUEkIFGpNyItSP93Ot852c3fZjEY8csV7m/TK/dVi7gkMRr+0+402Hm19/a7YFYnu6pxyQ8D++pws2vGz9aViGXl8bro3BhTF8UubKOlkDcpkH5VB8YrSmnsBuPjKeDg=
---

# pi-test：pi + pi-local-rag 0.5.0 本地中文 RAG 验证工作区

一个用于验证「本地、离线、纯 SQLite 的 RAG 在中文语料下是否真的可用」的工作区。这里没有业务代码，只有一套装好、改过、跑通并可复现的配置与语料。

> 本文所有数字均来自本机实测（数据库直读、配置文件读取、依赖 `package.json`）；标注「教程」的条目引自 `docs\pi-test-学习教程.md` 中的实测记录。

---

## 1. 项目定位

- **宿主**：pi（本地 CLI 形态的 AI Agent）。教程记录的版本为 v1.7.0，可执行文件 `C:\Users\x\.pi\agent\bin\pi`。
- **扩展**：`pi-local-rag` **0.5.0**（以项目级方式安装，见 `.pi\settings.json`），为 pi 提供本地知识库能力：文档分块 → 本地 ONNX 嵌入 → 存入 SQLite（FTS5 + sqlite-vec）→ 提问时先检索再注入上下文。
- **改造**：扩展源码被手工改造过两轮，目标是「中文能查到」+「出错不静默」。补丁直接改在安装目录，升级即被覆盖。
- **语料**：`docs\` 下 4 篇中文测试文档（教程本身已被排除出索引）。
- **价值**：整条链路（安装 → 配置 → 索引 → 检索 → 自动注入 → 中文适配 → 边界加固 → 回滚）都可复现，可当作「本地 RAG 最小可用样板」。

**当前索引状态（直读 `rag.db`）**：`files = 4`、`chunks = 10`、`chunks_fts` 使用 `tokenize='trigram'`、触发器 `chunks_ai / chunks_ad / chunks_au` 齐全、`metadata.last_build = 2026-12-13T12:01:23.242Z`、嵌入模型 `Xenova/all-MiniLM-L6-v2`。向量覆盖率按教程记录为 100%（10 块 / 10 向量）。

---

## 2. 目录结构

```
pi-test\
├─ README.md                      本文件
├─ .gitignore                     忽略本地依赖、索引库与临时产物
├─ RAG.txt                        最初的安装需求文档，保留备查
├─ docs\                          RAG 语料目录，即 config.json 的 trackedPaths
│  ├─ yn-sw-chuhai-notice.md      云南省企业出海服务「一件事」工作方案（6389 字节）
│  ├─ supply-chain.md             安全库存计算（497 字节）
│  ├─ hybrid-simulation.md        混合仿真综述片段（997 字节）
│  ├─ pi-local-rag.md             扩展自身说明，含 alpha 参数（684 字节）
│  └─ pi-test-学习教程.md          完整教程（46033 字节），被 excludePatterns 排除，不入索引
└─ .pi\                           pi 的项目级配置与数据，核心目录，勿随意删除
   ├─ settings.json               项目级包清单：{"packages":["npm:pi-local-rag"]}
   ├─ npm\node_modules\           扩展与全部依赖的安装目录（补丁打在这里）
   │  ├─ pi-local-rag\            扩展源码：index.ts / chunking.ts / indexing.ts /
   │  │                           search.ts / db.ts / embed.ts / config.ts / constants.ts / store.ts
   │  ├─ better-sqlite3\          SQLite 原生绑定（需与 Node ABI 匹配）
   │  ├─ sqlite-vec-windows-x64\  向量检索扩展（vec0）
   │  └─ @xenova\transformers\.cache\Xenova\all-MiniLM-L6-v2\   嵌入模型缓存（可离线复用）
   └─ rag\
      ├─ config.json              运行时配置（282 字节，必须无 BOM）
      ├─ rag.db                   索引数据库（1,744,896 字节 ≈ 1.7 MB）
      ├─ rag.db-wal               WAL 日志，随库生成
      └─ rag.db-shm               共享内存文件，随库生成
```

`.pi\npm\` 与 `.pi\rag\rag.db*` 均是本地可重建产物，已在 `.gitignore` 中忽略；`.pi\settings.json` 与 `.pi\rag\config.json` 是配置，需要保留。

---

## 3. 快速开始

### 3.1 三个必须同时满足的前提

安装失败最常见的原因不是命令写错，而是下面任一条不满足，且报错不会指向它：

1. **Node 必须是 24**。PATH 里若混入其它版本（如 22.x），加载 `better-sqlite3` 会报 `Cannot read properties of undefined (reading 'bind')`——报错在 JS 层，根因是原生模块 ABI 不匹配。
   ```powershell
   $env:PATH = "C:\Program Files\nodejs;" + $env:PATH
   node -v
   ```
2. **项目目录必须在 pi 的信任列表**。pi 只加载「信任目录」下的项目级包，文件为 `C:\Users\x\.pi\agent\trust.json`，其中需存在 `"C:\\Users\\x\\Downloads\\pi-test": true`。`/rag status` 的 `trusted` / `resolvedBy` 字段可直接确认。
3. **原生依赖能下载到二进制**。`sharp`、`better-sqlite3` 的预编译包默认从 GitHub 拉取，国内直连易超时，表现为「命令静默结束但目录不完整」。换 npmmirror 镜像可解决。

### 3.2 安装与首次索引

```powershell
cd C:\Users\x\Downloads\pi-test
$env:PATH = "C:\Program Files\nodejs;" + $env:PATH

# 项目级安装（-l 表示 local）
pi install npm:pi-local-rag -l
Get-Content .\.pi\settings.json     # 期望 {"packages":["npm:pi-local-rag"]}
```

首次使用模型需联网下载（Node 原生 fetch 不读系统代理，必须显式注入）：

```powershell
$env:HTTP_PROXY  = "http://127.0.0.1:7890"
$env:HTTPS_PROXY = "http://127.0.0.1:7890"
$env:NODE_USE_ENV_PROXY = "1"
```

在 pi 会话内执行：

```
/rag warmup                  # 主动加载模型，提前暴露代理/缓存问题
/rag index docs              # 首次索引，路径会自动写入 trackedPaths
/rag status                  # 看 files / chunks / vectorCoverage / storageScope / Patches
```

期望结果：`files=4`、`chunks=10`、`vectorCoverage=100%`、`storageScope=project`、`Patches=OK`。

### 3.3 自检「RAG 在对话里真的生效」

前几步只验证了「库里有数据」。真正的端到端验证：往 `docs\` 放一条只有该文件才知道的虚构事实，然后直接向 pi 提问；若模型答出并指明来源文件名，说明自动注入链路是通的。

---

## 4. 关键配置字段

文件 `.pi\rag\config.json`（当前实测值）：

| 字段 | 当前值 | 默认值 | 含义 |
| --- | --- | --- | --- |
| `ragEnabled` | `true` | `true` | 是否启用对话前的自动注入 |
| `ragTopK` | `5` | `5` | 每次检索/注入返回的块数 |
| `ragScoreThreshold` | `0.1` | `0.1` | 混合分低于此值直接丢弃；`/rag search`、`rag_query`、自动注入三处统一生效 |
| `ragAlpha` | **`0.65`** | `0.4` | BM25 权重，混合分 = α·BM25 + (1−α)·向量 |
| `ragStaleCheckMinutes` | `60` | `60` | 索引陈旧判定间隔（0 表示每次对话都检查） |
| `extraExtensions` | `[]` | `[]` | 追加可索引扩展名 |
| `excludeExtensions` | `[]` | `[]` | 从白名单中剔除扩展名 |
| `trackedPaths` | `["C:\\Users\\x\\Downloads\\pi-test\\docs"]` | `[]` | 索引跟踪根路径，`/rag untrack` 可移除 |
| `excludePatterns` | `["*学习教程*"]` | `[]` | gitignore 式排除；当前用于阻止教程正文自指污染检索 |

两个容易踩的点：

- **`ragAlpha` 为什么是 0.65**：默认向量模型 `all-MiniLM-L6-v2` 是英文模型，对中文语义排序不稳定；中文 BM25 在 trigram 加持下反而更准。因此把主导权压到关键词侧（`0.65·BM25 + 0.35·向量`），向量保留兜底价值。
- **BOM**：PowerShell 5.1 的 `Set-Content -Encoding utf8` 会写入 UTF-8 BOM。0.5.0 读取时已剥离 BOM、解析失败会打印告警、保存统一无 BOM；手工写配置仍建议用 `[IO.File]::WriteAllText($path, $json, [Text.UTF8Encoding]::new($false))`。

---

## 5. 常用 `/rag` 命令

| 命令 | 对应工具 | 说明 |
| --- | --- | --- |
| `/rag index <path>` | `rag_index{path}` | 索引文件/目录，路径自动加入 `trackedPaths` |
| `/rag search <query>` | `rag_query{query, limit?}` | 混合检索，返回 file / lines / tokens / bm25 / vector / hybrid / preview |
| `/rag status` | `rag_status{}` | 文件数、块数、模型、配置、作用域与三组自检（`Patches` / `Runtime` / `Index`） |
| `/rag find <glob>` | — | 按 glob 列出已索引文件 |
| `/rag rebuild [--force]` | — | 重新嵌入已跟踪文件；`--force` 清库并忽略 hash |
| `/rag refresh` | — | 增量刷新（陈旧检查也会自动触发） |
| `/rag prune` | — | 删除磁盘已不存在的文件对应的孤儿块 |
| `/rag untrack <path>` | — | 从 `trackedPaths` 移除路径 |
| `/rag warmup` | — | 主动加载嵌入模型 |
| `/rag clear` | — | 清空所有块 |
| `/rag exclude <pattern>` | — | 增删排除规则（`-pattern` 表示移除） |
| `/rag ext list\|add\|remove\|reset` | — | 管理扩展名白名单 |
| `/rag on` / `/rag off` | — | 开关自动注入 |

`Patches` 自检值得单独记：它检查 `db.ts` 是否含 `trigram`、`search.ts` 是否含 `buildFtsPlan`、`chunks_au` 触发器是否存在。**升级或重装 `pi-local-rag` 后若显示 `BROKEN`，说明补丁被覆盖了。**

---

## 6. 两轮改造要点

### 6.1 第一轮：让中文能被查到

改造前英文语料正常、中文几乎查不动（6 题只命中 2 题）。三层诊断结论：FTS 用默认 `unicode61` 分词不切中文、查询把整句当短语加引号、英文向量对中文区分度弱。对应三处改动：

1. **`db.ts`**：`chunks_fts` 改用 `tokenize='trigram'`，并在 `initSchema` 中检测旧库 DDL、不含 `trigram` 则 DROP 重建并回灌数据。
2. **`search.ts`**：新增查询构造（0.5.0 演化为 `buildFtsPlan`）——中文按 3 字符滑窗展开成多个词项再 `OR`，ASCII 词 ≥3 字符保留短语、<3 字符走 LIKE 兜底。
3. **`config.json`**：`ragAlpha` 由 0.4 提到 0.65，把排序主导权交回中文 BM25。

改造后 6 题 top1 全中（据教程记录，改造前 2/6）。

### 6.2 第二轮：26 条边界补齐

共 26 条（E01–E26），分 3 档优先级、7 个批次执行，结果：**已修 21 条、已缓解 5 条、未改 0 条**。几条影响最大的：

- **分块改为 450 字符硬上限**（`CHUNK_MAX_CHARS`）+ 行边界优先 + 单行超长时按字符硬切，替代旧版「50 行/1650 字符」，让块一定装得进注入窗口；`yn-sw-chuhai-notice.md` 因此从 2 块变为 7 块（教程实测）。
- **注入窗口 900 字符**（`INJECT_MAX_CHARS`），真截断时写入 `…[truncated N chars]` 标记，模型能知道自己看的是残段。
- **补 `chunks_au` 触发器**，块原地更新时 FTS 同步；**`chunks_vec` rowid 只由 `chunks.rowid` 驱动**，杜绝向量与块错位。
- **BM25 改绝对分映射**，消除「假满分」：改造后回归中最高分从清一色 1.000 落到 0.2–0.76 区间，top1 命中不变（教程第 11.4 节）。
- **兜底链串联带门限**：主计划 0 条 → 短 ASCII 词 LIKE → 仍 0 条 → 中文 2-gram；避免 2-gram 的高召回污染排序。
- **可见性类改动**：`ScanStats` 扫描统计、`missingVectors`、`Runtime` Node 版本告警、`/rag prune`、`/rag untrack`、`/rag warmup`、WAL + `busy_timeout`、BOM 剥离与解析告警。

P2 五条（OCR 页数上限、单文件块数上限、版本/模型迁移自检等）的共同原则是**只做可见性与防护，不改默认行为**。

---

## 7. 已知残余限制

第二轮的 21 条修复并未让系统「变强」，只是让它「不再静默出错」。以下是真实残留边界，不要假设它比实际更强：

1. **中文 2 字词偏弱**：`trigram` 只索引 ≥3 字符 token，2 字词（如「目标」「附件」）只能走 2-gram 兜底，而该通道仅在主计划 0 条时启用，关键限定词为 2 字时召回可能不足。
2. **短词 LIKE 兜底有成本**：`LIKE '%AI%'` 无索引可用，语料超 5000 块后明显变慢（当前 10 块无感）。
3. **中文 BM25 是字面近似而非语义理解**：滑窗 `OR` 提高召回，也可能召回「含相同三元组但语义无关」的块；同义改写主要依赖向量，而向量模型对中文偏弱。
4. **向量模型是英文模型**：可考虑换 `Xenova/paraphrase-multilingual-MiniLM-L12-v2`（同 384 维、表结构兼容、首次下载约 120 MB），换后必须 `rebuild --force`。
5. **索引体积**：`trigram` 倒排条目远多于 `unicode61`，同语料约 2–3 倍。
6. **无 OCR 能力边界仍在**：扫描版 PDF 抽不出文本，需外部 tesseract；P2 只加了页数上限，没有提升识别率。
7. **补丁不持久**：改动位于 `.pi\npm\node_modules\pi-local-rag`，升级/重装即被覆盖，自检只能「立刻知道」不能「自动恢复」。
8. **陈旧检查有延迟**：最长 `ragStaleCheckMinutes`（默认 60 分钟），新文件不会立刻可检索，急用请 `/rag refresh`。
9. **单机单库**：无权限隔离与多用户并发语义；删除磁盘文件后仍需 `/rag prune` 或 `rebuild --force` 才能从库内移除。

---

## 8. 回滚材料

0.5.0 的回滚材料**不在项目目录内**（避免污染工作区），存放在会话临时目录：

```
C:\Users\x\AppData\Roaming\Tencent\Marvis\User\oAN1i2QH86uNBwM8OqONfEKCbAK0\workspace\
conv_376170d3e7434baca0c80d92d777ecd8\temp\rollback\
```

当前清单（实测）：

| 文件 | 用途 |
| --- | --- |
| `rag_pre_v0.5.0.db` | 改造前的索引库快照（1,720,320 字节） |
| `db.ts` / `search.ts` / `embed.ts` / `config.ts` | 改造前的 4 个扩展源文件 |
| `search.ts.before-batch3` | 第二轮第 3 批之前的 `search.ts` |
| `config.json.batch1` | 第一轮批次的配置快照 |
| `pi-test-学习教程.md.bak` | 上一版教程 |
| `v2-before\` | 目录形式的早期快照 |

**注意**：该路径属于会话临时目录，可能随会话清理而失效。长期保存请自行复制到项目外一处稳定位置。

彻底回滚顺序：`/rag clear` → 用 `rag_pre_v0.5.0.db` 覆盖 `.pi\rag\rag.db` → 删除 `.pi\npm\node_modules\pi-local-rag` → 重装原版 → 恢复 `config.json`。由于 0.4.1 的库缺少新主键规则与 `chunks_au` 触发器，回滚后**更稳的做法是直接 `/rag rebuild --force` 重建**——数据由 `docs\` 原文重新生成，不会丢内容。

升级前的最小自保动作：

```powershell
Copy-Item .pi\npm\node_modules\pi-local-rag\db.ts     $env:TEMP\bak-db.ts
Copy-Item .pi\npm\node_modules\pi-local-rag\search.ts $env:TEMP\bak-search.ts
Copy-Item .pi\rag\rag.db                              $env:TEMP\bak-rag.db
```

升级后必查四件事：`Patches` 三项 `OK`；`search.ts` 仍有 `buildFtsPlan`；`ragAlpha=0.65` 且 `excludePatterns` 仍含 `*学习教程*`；`chunks=10`、覆盖率 100%、六题 top1 全中。

---

## 9. 完整教程

本文只覆盖「接手即用」所需的必要信息。链路的每一层（安装 → 配置与存储作用域 → 索引 → 检索 → 自动注入）、26 条边界明细、故障排查表、术语表，见：

**[docs\pi-test-学习教程.md](docs\pi-test-学习教程.md)**

排查问题时的建议顺序：先看 `/rag status` 的 `storageScope` / `storagePath`（确认库在哪），再看 `Patches`（确认补丁是否还在），最后才怀疑检索逻辑。
*（内容由AI生成，仅供参考）*
