---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 789e14b4706465793b57d0a492c88907_34852530f6fc11f1b4df52540072b1e8
    ReservedCode1: /d01hTzTOb+trPxJKlVpaJ7kzVKJ2Ki39c5HIhkup7aFBg7QjTBD659qU/HSaT6+NcImASg8HQLrF+V2Nz3h9uTO5MJPQfQJPotYxaW2B/SDqpgcxypVYjM/4cYbvV0oB86btTqTIg06fi8e6jTl5pE+likPW4rwN2NqBGLuVjHlHDhmTRqIqNucITU=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 789e14b4706465793b57d0a492c88907_34852530f6fc11f1b4df52540072b1e8
    ReservedCode2: /d01hTzTOb+trPxJKlVpaJ7kzVKJ2Ki39c5HIhkup7aFBg7QjTBD659qU/HSaT6+NcImASg8HQLrF+V2Nz3h9uTO5MJPQfQJPotYxaW2B/SDqpgcxypVYjM/4cYbvV0oB86btTqTIg06fi8e6jTl5pE+likPW4rwN2NqBGLuVjHlHDhmTRqIqNucITU=
---



# pi-test 项目学习教程：从安装到验证，理解一个可用的本地中文 RAG（v0.5.0）

> **写给"第一次接手这个项目的人"**。目标不是让你记住命令，而是让你能回答三个问题：
> 1. 这个项目里每个文件是干什么的？
> 2. 一条"我提问 → 模型答出正确文档内容"的链路，中间经过哪些环节？
> 3. 出问题时，我该从哪一层开始查？
>
> 全文基于 2026-12-13 本机实测，涉及具体数字处均标注实测值。当前扩展版本 **0.5.0**（在 0.4.1 基础上完成 26 条边界补齐）。

> **状态说明**：本文档位于 `docs/`，而 `docs/` 是 RAG 的 `trackedPaths`。为避免教程正文的自指描述污染检索结果（教程里出现的"pi-local-rag""alpha 参数""安全库存""混合仿真"等词会被当成语料命中），`config.json` 已配置
> `excludePatterns: ["*学习教程*"]`，本文档**不进入索引**。若想让它也能被检索，删除该 pattern 后 `/rag rebuild`。

---

## 目录

1. [项目定位：它到底是什么](#1-项目定位它到底是什么)
2. [全景：组件与四条链路](#2-全景组件与四条链路)
3. [目录与文件逐个说明](#3-目录与文件逐个说明)
4. [第一层：安装](#4-第一层安装)
5. [第二层：配置与存储作用域](#5-第二层配置与存储作用域)
6. [第三层：索引链路（文本 → 向量）](#6-第三层索引链路文本--向量)
7. [第四层：检索链路（问题 → 排序）](#7-第四层检索链路问题--排序)
8. [第五层：自动注入（检索结果 → 模型上下文）](#8-第五层自动注入检索结果--模型上下文)
9. [命令与工具对照表](#9-命令与工具对照表)
10. [检索改造第一轮：让中文能被查到](#10-检索改造第一轮让中文能被查到)
11. [边界补齐第二轮：26 条与 7 批](#11-边界补齐第二轮26-条与-7-批)
12. [从零复现一遍（完整步骤）](#12-从零复现一遍完整步骤)
13. [故障排查表](#13-故障排查表)
14. [残余边界与限制](#14-残余边界与限制)
15. [升级与回滚](#15-升级与回滚)
16. [术语表](#16-术语表)

---

## 1. 项目定位：它到底是什么

`C:\Users\x\Downloads\pi-test` **不是一个应用工程**，它是一个"验证工作区"：

- 宿主是 **pi**（本地 AI Agent，CLI 形态，本机 v1.7.0，可执行文件 `C:\Users\x\.pi\agent\bin\pi`）；
- 装了一个扩展 **pi-local-rag**（项目级，版本 **0.5.0**），给 pi 加上"本地知识库"能力：把你的文档切成块、算成向量存进本地 SQLite，回答问题时先检索再作答；
- 扩展源码被**手工改造过两轮**：第一轮解决"中文查不到"，第二轮系统性补齐 26 条边界，目标是**任何输入都不会静默出错**；
- `docs/` 里放了 4 篇测试语料（教程本身已排除），用来验证检索是否准确。

一句话：**pi-test = pi + pi-local-rag 0.5.0 + 两轮改造补丁 + 4 篇中文测试语料**。

它的价值在于：整条链路（安装 → 索引 → 检索 → 注入 → 中文适配 → 边界加固）都在本机跑通并留下了可复现的验证数据，可以当作"本地 RAG 最小可用样板"来学习。

---

## 2. 全景：组件与四条链路

```
┌──────────────────────────────────────────────────────────────┐
│  pi  (CLI Agent, Node 24)                                     │
│   ├─ 加载项目级包：.pi/settings.json → npm:pi-local-rag        │
│   └─ 只加载"信任目录"里的项目包：~/.pi/agent/trust.json         │
└───────────────┬──────────────────────────────────────────────┘
                │ 加载扩展
┌───────────────▼──────────────────────────────────────────────┐
│  pi-local-rag  (index.ts)                                     │
│   ├─ 命令层：/rag index|search|status|prune|untrack|warmup|... │
│   ├─ 工具层：rag_index / rag_query / rag_status                │
│   ├─ 自检层：Patches / Runtime / Stale check / BROKEN 标记      │
│   └─ 钩子层：before_agent_start → 自动注入检索结果              │
│        │                                                      │
│        ├── indexing.ts  收集 → 分块 → 嵌入 → 落库 → prune       │
│        ├── chunking.ts  白名单/排除/抽取/字符级分块/ScanStats    │
│        ├── search.ts    buildFtsPlan + 短词兜底 + 绝对评分      │
│        ├── db.ts        建表、3 个触发器、trigram 迁移、WAL      │
│        ├── embed.ts     本地推理 + 维度校验 + 逐条降级           │
│        └── store.ts     存储目录解析、路径常量                   │
└───────────────┬──────────────────────────────────────────────┘
                │ 读写
┌───────────────▼──────────────────────────────────────────────┐
│  .pi/rag/rag.db                                                  │
│    chunks / chunks_vec(vec0) / chunks_fts(trigram) / files       │
│  .pi/rag/config.json  权重、topK、阈值、跟踪路径、陈旧间隔        │
└──────────────────────────────────────────────────────────────┘
```

**四条链路，学习时按这个顺序理解最省力：**

| 链路 | 触发者 | 数据流向 | 关键文件 |
| --- | --- | --- | --- |
| ① 索引 | 手动 `/rag index docs` | 文件 → 文本 → 块 → 向量 → 表 | `chunking.ts` `indexing.ts` `embed.ts` `db.ts` |
| ② 检索 | 手动 `/rag search` 或 `rag_query` | 问题 → 查询计划 + 向量 → 混合排序 → 阈值过滤 | `search.ts` |
| ③ 自动注入 | 每次对话自动 | 用户消息 → 同 ② → 截断 → 隐藏消息 | `index.ts` 的 `before_agent_start` |
| ④ 维护 | `/rag rebuild/refresh/prune/status` | 增量判断、孤儿清理、统计自检 | `indexing.ts` `db.ts` `index.ts` |

理解顺序建议：**先看 ① 的数据长什么样（打开 rag.db 看 chunks 表），再看 ② 怎么把它排出来**。抽象描述记不住，看到真实的分块文本就通了。

---

## 3. 目录与文件逐个说明

### 3.1 项目目录（已清理中间产物）

| 路径 | 作用 | 说明 |
| --- | --- | --- |
| `C:\Users\x\Downloads\pi-test\` | 工作区根 | pi 在此目录启动时才使用**项目级**存储 |
| `docs\` | RAG 语料目录 | `trackedPaths` 指向此处 |
| `docs\hybrid-simulation.md` | 语料：混合仿真综述片段 | 1 块 |
| `docs\supply-chain.md` | 语料：安全库存计算 | 1 块 |
| `docs\pi-local-rag.md` | 语料：扩展自身说明（含 alpha 参数） | 1 块 |
| `docs\yn-sw-chuhai-notice.md` | 语料：云南省企业出海服务"一件事"工作方案 | 6389 字节 / 7 块 |
| `docs\pi-test-学习教程.md` | 本文档 | **已被 `excludePatterns` 排除**，不入索引 |
| `RAG.txt` | 最初的安装需求文档 | 一切从这里开始，保留备查 |
| `.pi\` | pi 的项目级配置与数据 | **核心目录，不要随意删** |

> **中间文件去向**：项目的调试留痕（`st1.txt`、`sr1.txt`、`reindex2.txt` 等 21 个输出文件）与验证副本目录 `.verify-mod\`（源码副本、诊断脚本、临时库）已在收尾时删除。回滚用的 `rag.db` 快照与改造前的 4 个源文件备份已移到会话 temp 目录 `...\conv_376170d3e7434baca0c80d92d777ecd8\temp\rollback\`，不再污染项目目录。

### 3.2 `.pi` 目录

| 路径 | 作用 | 是否可重建 |
| --- | --- | --- |
| `.pi\settings.json` | 项目级包清单 `{"packages":["npm:pi-local-rag"]}` | 可重写 |
| `.pi\npm\node_modules\pi-local-rag\` | 扩展源码（**补丁就打在这里**） | 重装即还原为官方版 |
| `.pi\npm\node_modules\better-sqlite3\build\Release\better_sqlite3.node` | SQLite 原生绑定（Node 24 / ABI v137） | 需重新下载 |
| `.pi\npm\node_modules\sqlite-vec-windows-x64\vec0.dll` | 向量检索扩展 | 随依赖安装 |
| `.pi\npm\node_modules\@xenova\transformers\.cache\Xenova\all-MiniLM-L6-v2\` | 嵌入模型缓存 | 需联网+代理重下 |
| `.pi\rag\rag.db` | **索引数据库**（约 1.7 MB / 4 文件 / 10 块） | `/rag rebuild --force` |
| `.pi\rag\config.json` | 运行时配置（必须无 BOM） | 可手写 |

### 3.3 扩展源码文件（读代码从这里入手）

| 文件 | 职责 | 0.5.0 的关键点 |
| --- | --- | --- |
| `index.ts` | 扩展入口：命令注册、3 个工具、注入钩子、状态自检 | 阈值统一、注入截断标记、`prune/untrack/warmup`、`Patches` 自检、Node 守卫 |
| `chunking.ts` | 文件收集、文本抽取（PDF/DOCX/OCR）、分块 | `CHUNK_MAX_CHARS=450`、真实行号、`ScanStats`、`OCR_MAX_PAGES` |
| `indexing.ts` | 索引主流程 | CJK 感知 token 估算、`pruneMissing`、`missingVectors`、维度校验、逐条降级 |
| `search.ts` | **检索核心** | `buildFtsPlan`、短词 LIKE 兜底、2-gram 兜底、绝对评分映射、空词项守卫 |
| `db.ts` | 建表、触发器、迁移、统计 | `trigram` DDL + 旧库迁移、`chunks_au` 触发器、新主键规则、`getIndexStats`、WAL 参数 |
| `embed.ts` | 嵌入推理 | 批大小 64、每批让出事件循环、`warmup()` |
| `config.ts` | 配置默认值与读写 | BOM 剥离、解析失败告警、无 BOM 保存、`ragStaleCheckMinutes` |
| `constants.ts` | 常量 | 模型名、维度 384、`CHUNK_MAX_CHARS=450`、`INJECT_MAX_CHARS=900`、候选池系数 |
| `store.ts` | 存储目录解析、路径常量 | 作用域判定 `project/global` |

---

## 4. 第一层：安装

### 4.1 三个必须同时满足的前提

安装失败最常见的不是"命令写错"，而是下面三条有任一条不满足，且**报错信息不会指向它们**：

1. **Node 版本必须是 24**。本机 PATH 中曾存在 Marvis 自带的 Node 22.12.0，加载 `better-sqlite3` 时报
   `TypeError: Cannot read properties of undefined (reading 'bind')`——报错在 JS 层，根因是原生模块 ABI 不匹配。
   解决：`$env:PATH = "C:\Program Files\nodejs;" + $env:PATH`（该目录下为 v24.20.0）。
   > 0.5.0 起，`/rag status` 会显示 `Runtime: node vXX`，低于 24 时附告警——但**只是告警，不会自动切换运行时**。
2. **目录必须在 pi 的信任列表**。扩展装上了也不加载，因为 pi 只加载信任目录下的项目级包。
   文件：`C:\Users\x\.pi\agent\trust.json`，需要出现 `"C:\\Users\\x\\Downloads\\pi-test": true`。
   `rag_status` 的 `trusted` 与 `resolvedBy` 字段可直接确认。
3. **原生依赖能下载到二进制**。`sharp`（libvips）与 `better-sqlite3` 的预编译包默认从 GitHub 拉取，国内直连会超时，
   表现为"安装命令静默结束但目录不完整"。用 `npmmirror` 镜像解决。

### 4.2 安装动作

```powershell
# 进入工作区
cd C:\Users\x\Downloads\pi-test

# 固定 Node 24
$env:PATH = "C:\Program Files\nodejs;" + $env:PATH
node -v   # 期望 v24.20.0

# 项目级安装（-l 表示 local）
pi install npm:pi-local-rag -l

# 校验：settings.json 是否生成
Get-Content .\.pi\settings.json
# 期望 {"packages":["npm:pi-local-rag"]}
```

若 `better_sqlite3.node` 缺失，需从镜像下载对应 ABI（Node 24 → `node-v137`）的预编译包，解压后放入
`.pi\npm\node_modules\better-sqlite3\build\Release\`。

### 4.3 关键依赖各自的作用（理解链路时有用）

| 依赖 | 作用 | 缺了会怎样 |
| --- | --- | --- |
| `better-sqlite3` | 同步 SQLite 驱动 | 无法打开数据库，原生绑定报错 |
| `sqlite-vec` | `vec0` 虚拟表，向量近邻检索 | 无 `chunks_vec` 表，检索退化为纯 BM25 |
| `@xenova/transformers` | 本地跑嵌入模型（WASM/ONNX） | 无法生成向量 |
| `pdf-parse` / `mammoth` / `turndown` | PDF、DOCX、HTML → 纯文本 | 只能索引纯文本与代码 |
| `ignore` | gitignore 式排除规则 | `excludePatterns` 失效 |
| `sharp` | 图片处理（OCR prep） | 安装期下载易超时 |

### 4.4 模型首次下载（需要代理）

模型 `Xenova/all-MiniLM-L6-v2` 首次使用时会从 HuggingFace 下载，Node 原生 fetch 不读系统代理，必须显式注入：

```powershell
$env:HTTP_PROXY  = "http://127.0.0.1:7890"
$env:HTTPS_PROXY = "http://127.0.0.1:7890"
$env:NODE_USE_ENV_PROXY = "1"
```

0.5.0 新增主动预热：`/rag warmup`（或工具内部调用 `warmup()`）会直接触发模型加载，失败时打印代理与 `HF_ENDPOINT` 提示，而不是等第一次检索时莫名超时。

下载后缓存到 `.pi\npm\node_modules\@xenova\transformers\.cache\Xenova\all-MiniLM-L6-v2`，**之后可离线使用**。缓存丢失 = 需要重新下载，这是"昨天好好的今天连不上"的常见原因之一。

---

## 5. 第二层：配置与存储作用域

### 5.1 存储位置是怎么定的

`store.ts` 的解析顺序（理解这条能避免"索引写错地方"）：

```
1. 环境变量 PI_RAG_DIR        → 用它
2. 从当前工作目录向上找 .pi/rag  → 找到就用（项目级）
3. 都没有                      → 回退 ~/.pi/rag（全局）
```

因此在 `pi-test` 目录里启动 pi 用项目级库，在别处启动则可能落到全局库。`rag_status` 的 `storageScope` 与 `storagePath` 直接给出结果。**排查"我的索引怎么没了"时，第一步就看这两个字段。**

### 5.2 配置字段含义（当前实测值）

文件：`.pi\rag\config.json`

| 字段 | 当前值 | 默认值 | 含义 |
| --- | --- | --- | --- |
| `ragEnabled` | `true` | `true` | 是否启用自动注入 |
| `ragTopK` | `5` | `5` | 每次注入/查询返回的块数 |
| `ragScoreThreshold` | `0.1` | `0.1` | 混合分低于此值直接丢弃（`/rag search` 与 `rag_query` 同样生效） |
| `ragAlpha` | **`0.65`** | `0.4` | **BM25 权重**，混合分 = α·BM25 + (1−α)·向量 |
| `extraExtensions` | `[]` | `[]` | 追加可索引扩展名 |
| `excludeExtensions` | `[]` | `[]` | 从白名单里剔除 |
| `trackedPaths` | `["...\\pi-test\\docs"]` | `[]` | 索引跟踪根路径；`/rag untrack` 可移除 |
| `excludePatterns` | **`["*学习教程*"]`** | `[]` | gitignore 式排除，当前用于排除本文档 |
| `ragStaleCheckMinutes` | `60` | `60` | 索引陈旧判定间隔（0 表示每次对话都检查） |

`ragAlpha` 从 0.4 提到 0.65，就是"更信关键词、少信向量"——因为默认向量模型对中文语义排序不可靠（见第 10 节）。

### 5.3 一个真实的坑：BOM

PowerShell 5.1 的 `Set-Content -Encoding utf8` 会写 UTF-8 BOM。改造前 `loadConfig()` 用 `JSON.parse` 读取，遇 BOM 抛错，被 `catch` 吞掉后**静默返回默认配置**——现象是"我改了 alpha，检索没变化，也没报错"。

0.5.0 的处理：

- 读取时先剥离 `\uFEFF`，BOM 不再导致解析失败；
- 真解析失败时**打印 stderr 告警**，不再静默；
- `saveConfig` 统一写无 BOM UTF-8。

手工写配置仍建议无 BOM：

```powershell
$json = '{"ragEnabled":true,"ragTopK":5,"ragScoreThreshold":0.1,"ragAlpha":0.65,"ragStaleCheckMinutes":60,"extraExtensions":[],"excludeExtensions":[],"trackedPaths":["C:\\Users\\x\\Downloads\\pi-test\\docs"],"excludePatterns":["*学习教程*"]}'
[IO.File]::WriteAllText("$pwd\.pi\rag\config.json", $json, [Text.UTF8Encoding]::new($false))
```

---

## 6. 第三层：索引链路（文本 → 向量）

`/rag index docs` 或工具 `rag_index` 之后，内部依次发生：

### 6.1 收集文件（`chunking.ts`）

过滤规则，任一不满足即跳过：

- **扩展名白名单**：`.md .mdx .txt .rst`，各类源码（`.ts .py .rs .go .java ...`），配置（`.json .yaml .toml .ini`），表格（`.csv .tsv`），脚本，`.sql` 等；PDF/DOCX 单独走二进制文档通道；
- **大小上限**：文本 500 KB，PDF/DOCX 10 MB；
- **跳过目录**：`node_modules` `.git` `.next` `dist` `build` `__pycache__` `.venv` `venv` `.cache`；
- **`excludePatterns`**：`ignore` 库解析，支持 `*.log`、`docs/**/tmp`、`*学习教程*` 等写法；
- 首次 `index` 传入的路径会被**自动追加进 `trackedPaths`**（这就是 `docs` 出现在配置里的原因）；
- 0.5.0 的 `ScanStats` 会记录"扫过多少、命中黑名单多少、超限多少、编码失败多少"，`rag_status` 直接展示，避免"文件明明在却索引不上"无法解释。

### 6.2 分块（`chunkText`）

0.5.0 的分块是**字符级硬上限 + 行边界优先**，不是旧版的"50 行"：

- 单块字符上限 `CHUNK_MAX_CHARS = 450`；
- 按行累加，超过 450 就在此结束一块；单行本身超过 450 时**按字符硬切**（5000 字符的单行 → 12 块，`lineRanges` 全部标 `1-1`，表示同属第 1 行）；
- 剔除 `trim()` 后长度 ≤ 20 字符的块（避免标点、空行碎片入索引）；
- 记录真实 `lineStart` / `lineEnd`，检索结果里能给出"第几行到第几行"。

实测：`yn-sw-chuhai-notice.md` 6389 字节 → **7 块**（旧版 2 块 1650/653 字符，远超注入窗口）。**450 这个数字是"分块上限"与"注入上限"对齐的结果**：块 ≤ 450 字符，注入每块保留 900 字符就必然装得下整块，不会再出现"答案在块尾被截断"。代价是块数变多、平均语义密度下降，因此更依赖 contextual 的相邻块共同命中。

### 6.3 嵌入（`embed.ts`）

- 模型 `Xenova/all-MiniLM-L6-v2`，输出 **384 维**；
- `pooling: "mean"` + `normalize: true` → 单位向量，向量距离可直接转余弦相似度；
- 批大小 **64**，每批之间 `setTimeout(0)` 让出事件循环，避免卡死界面；
- 0.5.0 加固：嵌入前**校验维度**，与建表声明的 384 不一致时直接报错停机（而不是写进库才发现检索全乱）；单条文本嵌入失败时**逐条降级重试**，仍失败的块标记为未嵌入，计入 `missingVectors`。

### 6.4 写入（`db.ts`）

表结构：

| 表 | 类型 | 内容 |
| --- | --- | --- |
| `chunks` | 普通表 | 块正文、文件路径、行号、`chunk_hash`、tokens |
| `chunks_fts` | FTS5 虚拟表 | 全文索引，`tokenize='trigram'`，`content_rowid=rowid` |
| `chunks_vec` | vec0 虚拟表 | `embedding float[384]` |
| `files` | 普通表 | 文件级 hash、块数、是否已嵌入 |
| `metadata` | 普通表 | `last_build`、`embedding_model` |

一致性靠**触发器**而不是应用代码，0.5.0 补齐为三个：

```sql
CREATE TRIGGER chunks_ai AFTER INSERT ON chunks BEGIN
  INSERT INTO chunks_fts(rowid, chunk_content, file_path)
  VALUES (new.rowid, new.chunk_content, new.file_path);
END;
CREATE TRIGGER chunks_ad AFTER DELETE ON chunks BEGIN
  DELETE FROM chunks_fts WHERE rowid = old.rowid;
END;
CREATE TRIGGER chunks_au AFTER UPDATE OF chunk_content, file_path ON chunks BEGIN
  INSERT INTO chunks_fts(chunks_fts, rowid, chunk_content, file_path)
  VALUES ('delete', old.rowid, old.chunk_content, old.file_path);
  INSERT INTO chunks_fts(rowid, chunk_content, file_path)
  VALUES (new.rowid, new.chunk_content, new.file_path);
END;
```

含义：**只要往 `chunks` 插一行，FTS 自动同步**；删一行，FTS 自动清理；**改一行，FTS 也随之更新**（旧版缺 `chunks_au`，原地更新后 FTS 里留着旧文本，检索会返回已删除的内容）。

主键规则同时收紧：`chunks_vec` 的 rowid **只允许由 `chunks.rowid` 驱动**，不再用自增或哈希偏移——这是为了杜绝旧版偶发的"向量与块错位"。`initSchema` 检测到旧规则建的表会迁移重建。

### 6.5 增量：hash 跳过与孤儿清理

`files.hash` 保存文件内容 hash。再次索引时 hash 未变 → 跳过该文件（`skipped` 计数），因此重复 `index` 很快。`rebuild --force` 则忽略 hash 并清库重建。

0.5.0 新增 `/rag prune`：删除磁盘上已不存在的文件对应的所有块（孤儿块）。旧版删了 md 文件，库里仍留着它的块直到 `rebuild --force`，会持续污染检索。`prune` 是**幂等且有计数输出**的安全操作（只删块，不碰磁盘文件）。

---

## 7. 第四层：检索链路（问题 → 排序）

`hybridSearch(query, limit, alpha)` 的完整流程（0.5.0）：

```
query
 ├─ buildFtsPlan(query) ──► 主计划：CJK 3-gram 滑窗 OR / ASCII ≥3 短语
 │                          （取 bm25 最低 N 条，N = max(limit*20, 200)）
 │                            └─ 全空时回退整句 LIKE
 ├─ 主计划返回 0 条 ──────► 兜底一：短 ASCII 词 LIKE（"AI""5G""IP"）
 │                            └─ 仍 0 条 → 兜底二：中文 2-gram FTS 查询
 └─ embed(query) ────────► chunks_vec MATCH，取最近 M 条（M = max(limit*10, 100)）
        ▼
 两路 rowid 并集 → 回查 chunks 拿正文
        │
        ├─ BM25 分：绝对分映射（本次命中的最低分为 0、最高分为 1；全相同则全置 1）
        ├─ 向量分：L2 距离 → 余弦 (1 - d²/2) → min-max 归一化
        ├─ 文件名加成：查询首词出现在 file_path 中 → bm25 × 1.5（封顶 1）
        ▼
 hybrid = alpha*bm25 + (1-alpha)*vector     ← 只有向量路为空时退化为纯 BM25
        ▼
 过滤 hybrid < ragScoreThreshold → 降序 → 取 limit 条
```

### 7.1 中文改造后最关键的函数：`buildFtsPlan`

```ts
const CJK_RE = /[\u3040-\u30ff\u3400-\u4dbf\u4e00-\u9fff\uf900-\ufaff]/;
// 中文片段：按 3 字符滑窗切成词项，OR 连接
// ASCII 片段：长度 ≥3 保留短语写法，<3 单独收集（交给短词兜底）
// 结果示例（"企业出海一件事"）：
//   primary : "企业出" OR "业出海" OR "出海一" OR "海一件" OR "一件事"
//   short   : []            （若查询含 "AI" → ["AI"]）
//   fallback: 整句 LIKE 模式（primary 为空时使用）
```

为什么要滑窗：`trigram` 分词器把文本切成连续 3 字符的 token，**一个 7 字短语本身不是一个 token**，直接当短语匹配会命中 0。拆成 5 个三字词项再 `OR`，只要块里出现其中任意一个三元组就能被召回，再由 BM25 打分排序。

### 7.2 三处 0.5.0 的检索修正

1. **假满分消失**：旧版 BM25 用"本次候选内的 min-max"归一化，只要候选池里有一两条弱命中，最强的那条就必然被拉到 1.0，看起来"完美命中"其实没有区分度。0.5.0 改为**绝对分映射**（`1 - raw/maxRaw` 类的单调映射，不依赖候选池），分数现在能真实反映匹配强度——回归里可以看到最高分从清一色 1.000 落到 0.6~0.76 区间，top1 命中不变。
2. **短词不再丢**：`AI`/`5G`/`IP` 这类 2 字符 ASCII 词在 trigram 下无 token，旧版直接丢弃（等于用户搜不到）。0.5.0 走 LIKE 兜底通道。
3. **阈值入口统一**：旧版 `/rag search` 与 `rag_query` 不走 `ragScoreThreshold`，自动注入走——同一问题三种结果。0.5.0 三者共用同一过滤阈值。

### 7.3 为什么 `alpha` 是 0.65

- 向量模型是英文模型，对中文语义的区分度弱，单独用 top1 只有 2/6；
- 中文 BM25 在 trigram 加持下反而准；
- 所以把权重压到关键词侧：`0.65 * BM25 + 0.35 * 向量`。向量仍保留兜底价值（同义改写、错别字）。

---

## 8. 第五层：自动注入（检索结果 → 模型上下文）

钩子：`pi.on("before_agent_start", ...)`，**每次用户发消息都会跑一次**。

流程与设计要点：

1. `ragEnabled = false` 直接返回，不做任何事；
2. 打开库，统计 `totalChunks`，为 0 直接返回（省掉无意义检索）；
3. **陈旧检查有节流**：间隔由 `ragStaleCheckMinutes` 控制（当前 60 分钟，0 表示每次都查）。检查到索引陈旧时，按 `trackedPaths` 重新走文件系统，把新增/修改文件增量索引一遍——**这是"新丢进 docs 的文件不用手动 index 也会被检索到"的原因**；
4. 用**用户当前这条消息原文**作为 query 调 `hybridSearch(prompt, ragTopK, ragAlpha)`；
5. 过滤 `hybrid < ragScoreThreshold` 的块；
6. 拼成注入文本，每块格式：

```
### 文件名 (lines 1-49, score 0.63)
```
块正文（最多 900 字符；超出时末尾附 …[truncated N chars]）
```
```

7. 以 `customType: "rag"` 的**消息**形式插入，且 `display: false`（界面不展示）。

**为什么注入成消息而不是拼进 system prompt**：system prompt 在整个会话内稳定，可被服务端 KV cache 复用；每轮往里塞检索结果会让缓存失效、延迟上升。放在用户问题之后还符合"近因效应"，模型对紧邻问题的材料利用率更高。

**0.5.0 的注入修正**：

- 单块窗口从 600 → **900 字符**，配合 450 的块上限，整块必然装得下；
- 真发生截断时**显式写入 `…[truncated N chars]` 标记**，模型知道自己看的是残段，不会再假装答全；
- 每块头部带 `score`，便于人工核对排序是否合理。

---

## 9. 命令与工具对照表

同一个能力有两套入口：面向人的斜杠命令，面向 agent 的工具调用。

| 斜杠命令 | 工具 | 说明 |
| --- | --- | --- |
| `/rag index <path>` | `rag_index{path}` | 索引文件/目录，自动加入 `trackedPaths` |
| `/rag search <query>` | `rag_query{query, limit?}` | 混合检索，返回 file/lines/tokens/bm25/vector/hybrid/preview |
| `/rag status` | `rag_status{}` | 文件数、块数、token、模型、配置、作用域、自检结果 |
| `/rag find <glob>` | — | 按 glob 列出已索引文件 |
| `/rag rebuild [--force]` | — | 重新嵌入已跟踪文件；`--force` 清库并忽略 hash |
| `/rag refresh` | — | 增量刷新（也由陈旧检查自动触发） |
| `/rag prune` | — | **0.5.0 新增**：删除磁盘已不存在的文件对应的孤儿块 |
| `/rag untrack <path>` | — | **0.5.0 新增**：从 `trackedPaths` 移除路径 |
| `/rag warmup` | — | **0.5.0 新增**：主动加载嵌入模型，提前暴露代理/缓存问题 |
| `/rag clear` | — | 清空所有块 |
| `/rag exclude <pattern>` | — | 增删 gitignore 式排除；`-pattern` 表示移除 |
| `/rag ext list\|add\|remove\|reset` | — | 管理扩展名白名单 |
| `/rag on` / `/rag off` | — | 开关自动注入 |

`rag_status` 现在额外返回三组自检信息：

- `Patches`：`db.ts` 是否含 `trigram`、`search.ts` 是否含 `buildFtsPlan`、`chunks_au` 触发器是否存在——**补丁被升级覆盖时会直接标 `BROKEN`**；
- `Runtime`：Node 版本、存储作用域、`trusted`、`resolvedBy`；
- `Index`：`files / chunks / vectorsEmbedded / vectorCoverage / missingVectors`。旧版 `vectorsEmbedded` 恒为 0 的统计缺陷已修，现在与 `SELECT COUNT(*) FROM chunks_vec` 一致。

---

## 10. 检索改造第一轮：让中文能被查到

这一节是整个项目最有价值的部分：**如何定位一个"看起来能用、实际查不到"的检索系统**。

### 10.1 症状

英文语料正常，中文语料（云南省企业出海工作方案）几乎不动：问"工作目标是什么"返回空或不相关。

### 10.2 三层诊断

| 层 | 检查手段 | 结论 |
| --- | --- | --- |
| FTS 分词 | `sqlite_master` 查 `chunks_fts` DDL；直接 `MATCH` 中文词 | `unicode61` 不切分中文，token 为整段文本，中文词命中 0 |
| 查询构造 | 读 `search.ts` | 中文整句被整体加引号当短语，不可能命中 |
| 向量 | 单独用 `chunks_vec` 排序 | 英文模型 + 中文文本，top1 准确率约 2/6 |

三个问题叠加：**FTS 完全失效、查询构造放大了失效、向量只能兜住一小半**。

### 10.3 三处改动

**改动一：`db.ts` — FTS 改用 trigram，并兼容旧库**

```sql
CREATE VIRTUAL TABLE chunks_fts USING fts5(
  chunk_content, file_path,
  content_rowid=rowid,
  tokenize = 'trigram'
);
```

旧库迁移（`initSchema` 内）：读 `sqlite_master` 中 `chunks_fts` 的 DDL，若不含 `trigram` 则 `DROP` 重建并回灌：

```sql
INSERT INTO chunks_fts(rowid, chunk_content, file_path)
  SELECT rowid, chunk_content, file_path FROM chunks;
```

迁移包在 `try/catch` 里，失败不阻断扩展加载，之后可 `rebuild` 修复。

**改动二：`search.ts` — 新增 `buildFtsQuery`（0.5.0 演化为 `buildFtsPlan`）**

替代原来的 `query.split(/\s+/).map(t => `"${t}"`).join(" ")`：

- 含 CJK 的词按 3 字符滑窗展开；
- ASCII 词 ≥3 字符保留短语，<3 收集进 `short` 走 LIKE 兜底；
- 词项 `OR` 连接并去重；
- 全部为空时回退整句短语／LIKE。

**改动三：`config.json` — `ragAlpha` 0.4 → 0.65**

把排序主导权从不可靠的英文向量，交回可靠的中文 BM25。

### 10.4 第一轮验证结果（改造当时实测）

索引：4 文件 / 5 块 / 833 tokens；`chunks_fts` DDL 含 `tokenize='trigram'`。

| 问题 | 命中 | hybrid |
| --- | --- | --- |
| 企业出海一件事的工作目标是什么 | `yn-sw-chuhai-notice.md` | 0.839 |
| 云南省企业出海服务由哪些部门负责 | `yn-sw-chuhai-notice.md` | 1.000 |
| 企业出海一件事的附件有几个 | `yn-sw-chuhai-notice.md` | 0.828 |
| alpha 参数的默认值是多少 | `pi-local-rag.md` | 0.812 |
| 安全库存怎么计算 | `supply-chain.md` | 1.000 |
| 混合仿真把哪几种仿真方法组合在一起 | `hybrid-simulation.md` | 0.661 |

自动注入端到端：问"企业出海服务一件事的业务办理窗口计划什么时候在云南政务服务网上线？"，模型答"2027 年 1 月底前（来源文件：yn-sw-chuhai-notice.md）"。

**改造前 2/6，改造后 6/6。** 注意这批分数里出现的 `1.000` 是评分缺陷造成的假满分，第二轮改造后已修正（见 11.4）。

---

## 11. 边界补齐第二轮：26 条与 7 批

第一轮解决了"能不能查到"，第二轮解决"会不会静默错"。共 26 条边界（E01–E26），按优先级分 3 档，按依赖关系分 7 批执行：**已修 21 条、已缓解 5 条、未改 0 条**。

### 11.1 26 条一览

| 编号 | 优先级 | 问题 | 处置 |
| --- | --- | --- | --- |
| E01 | P0 | 分块 50 行/1650 字符，超注入窗口 | 改为 450 字符硬上限 + 行边界优先 + 单行硬切 |
| E02 | P0 | 注入截断 600 字符，静默丢内容 | 窗口 900 + `…[truncated N chars]` 显式标记 |
| E03 | P0 | 无 `chunks_au` 触发器，更新后 FTS 留旧文本 | 增加 UPDATE 触发器（delete+insert） |
| E04 | P0 | `chunks_vec` rowid 与块可能错位 | rowid 只由 `chunks.rowid` 驱动，旧表迁移 |
| E05 | P0 | 嵌入维度不校验，写错库才暴露 | 嵌入前校验 384，不符即停 |
| E06 | P0 | 单条嵌入失败整批崩 | 逐条降级重试，失败计入 `missingVectors` |
| E07 | P0 | token 估算按 ASCII 计，9 倍高估 | CJK 感知估算（中文≈1 token/字） |
| E08 | P0 | 短 ASCII 词（AI/5G/IP）无 token 直接丢 | LIKE 兜底通道 |
| E09 | P0 | 阈值过滤仅在自动注入生效，三入口不一致 | 统一走 `ragScoreThreshold` |
| E10 | P1 | BM25 min-max 造成假满分 | 改绝对分映射 |
| E11 | P1 | 主查询空结果后无任何兜底 | 短词 LIKE → 2-gram 两级兜底（带守卫，见 11.3） |
| E12 | P1 | 空串/纯空白/纯标点查询未短路 | 空词项守卫，返回空结果 |
| E13 | P1 | 删文件后库内残留块 | `/rag prune` 清孤儿 |
| E14 | P1 | `vectorsEmbedded` 恒 0，覆盖率不可信 | 修 `getIndexStats`，新增 `missingVectors` |
| E15 | P1 | BOM 导致配置静默回退 | 剥离 BOM + 解析失败告警 + 无 BOM 保存 |
| E16 | P1 | 陈旧检查固定 1 小时不可配 | `ragStaleCheckMinutes` 可配 |
| E17 | P1 | 补丁被升级覆盖无感知 | `Patches` 自检，缺失标 `BROKEN` |
| E18 | P1 | Node 版本不符只有原生报错 | `Runtime` 显示版本 + 告警 |
| E19 | P1 | `trackedPaths` 只能加不能减 | `/rag untrack` |
| E20 | P1 | 扫描统计不可见 | `ScanStats`（扫描/黑名单/超限/编码失败） |
| E21 | P1 | 模型首次加载失败提示缺失 | `/rag warmup` + 代理/HF_ENDPOINT 提示 |
| E22 | P2 | OCR 无页数上限，巨型扫描 PDF 卡死 | `OCR_MAX_PAGES` 上限 + 超限告警（不静默） |
| E23 | P2 | 无 WAL/忙等参数，多实例易 locked | 启用 WAL、`busy_timeout` |
| E24 | P2 | 无单文件块数上限，巨型文件拖垮索引 | 单文件块数上限 + 截断告警 |
| E25 | P2 | 版本/模型迁移无自检 | `metadata` 记录模型与版本，不符提示 `rebuild` |
| E26 | P2 | 文档与代码脱节 | README/CHANGELOG 0.5.0、本教程 |

P2 五条的共同处理原则：**只做可见性与防护，不改默认行为**——除非用户显式触发，否则不改变既有输出。

### 11.2 七个批次

| 批 | 内容 | 验证脚本 | 结果 |
| --- | --- | --- | --- |
| 1 | 分块与注入（E01 E02 E07 E20） | `verify_batch1b.mjs` | 6/6，coverage 100%，alpha 0.65 |
| 2 | 检索评分与阈值（E09 E10 E12） | `verify_batch2.mjs` | 6/6，`hyb_ge_0.999=0`（假满分消失） |
| 3 | FTS 与查询计划（E03 E11） | `verify_batch3.mjs` | 6/6，空串/空格/`？？？` 均 rows=0 |
| 4 | 嵌入与库一致性（E04 E05 E06 E14） | `test_chunk.mjs` + 手工 | 5000 字符单行切 12 块，lineRanges 全 `1-1` |
| 5–7 | 维护/运行时/文档（E08 E13 E15–E19 E21–E26） | `verify_batch5_7.mjs` | 23 项全部通过 |

> 说明：上述脚本属于一次性验证工具，**验证完成后已从项目目录删除**，不随项目交付（其断言结论已固化在本文档与本项目回归基线中）。若需复跑，请按 11.4 的基线自行重建三组最小断言：①六题 top1 命中；②空查询 rows=0；③补丁自检三项 PASS。

### 11.3 两处值得记住的设计取舍

**取舍一：450 字符块长，牺牲语义密度换"不被截断"**

块越大，单块语义越完整，越容易被向量模型区分；但注入窗口有限，块超窗口就等于答案可能落在被截断的那一半。这里选择**块 ≤ 窗口**，把"完整性"的责任交给 topK=5 的多块拼接，而不是单块承载。

**取舍二：2-gram 兜底必须带守卫，否则会污染排序**

中文 2-gram 召回率极高（几乎任何中文块都能命中几个二字组），若无条件启用，弱命中会把强命中挤出候选池。因此 0.5.0 的兜底链路是**串联且带门限**的：

```
主计划(3-gram/短语) 有结果 → 不再兜底
       ↓ 0 条
短 ASCII 词 LIKE（仅当查询含短 ASCII 词）
       ↓ 仍 0 条
中文 2-gram FTS（仅在主计划 0 条时才启用）
```

回归里 `hyb_ge_0.999=0` 与六题 6/6 同时成立，就是这个守卫起作用的证据。

### 11.4 0.5.0 回归基线（当前实测）

索引：**4 文件 / 10 块 / 10 向量 / 覆盖率 100% / 2558 tokens**；`lastBuild=2026-12-13T12:01:23Z`。

| 问题 | top1 命中 | hybrid |
| --- | --- | --- |
| 企业出海一件事的工作目标是什么 | `yn-sw-chuhai-notice.md` | 0.626 |
| 云南省企业出海服务由哪些部门负责 | `yn-sw-chuhai-notice.md` | 0.756 |
| 企业出海一件事的附件有几个 | `yn-sw-chuhai-notice.md` | 0.212 |
| alpha 参数的默认值是多少 | `pi-local-rag.md` | 0.506 |
| 安全库存怎么计算 | `supply-chain.md` | 0.727 |
| 混合仿真把哪几种仿真方法组合在一起 | `hybrid-simulation.md` | 0.696 |

**6/6 全对，且最高分不再是 1.000**——分数重新具备区分度。端到端验证：在真实 pi 会话里问"2027年1月底前要上线什么窗口？相关文件是哪个？"，回答正确并给出 `yn-sw-chuhai-notice.md`。

---

## 12. 从零复现一遍（完整步骤）

假设已装好 pi，从空目录开始。

**步骤 1｜准备环境**

```powershell
cd C:\Users\x\Downloads\pi-test
$env:PATH = "C:\Program Files\nodejs;" + $env:PATH   # 必须 Node 24
node -v
```

**步骤 2｜安装扩展 + 信任目录**

```powershell
pi install npm:pi-local-rag -l
Get-Content .\.pi\settings.json      # 期望有 npm:pi-local-rag
# 确认 C:\Users\x\.pi\agent\trust.json 中本目录为 true
```

**步骤 3｜（可选）配代理 + 预热模型**

```powershell
$env:HTTP_PROXY="http://127.0.0.1:7890"; $env:HTTPS_PROXY=$env:HTTP_PROXY; $env:NODE_USE_ENV_PROXY="1"
# 在 pi 会话里：/rag warmup
```

**步骤 4｜首次索引**

在 pi 会话里：`/rag index docs`，期望类似
`Indexed 4 files (10 chunks, embeddings generated). 0 unchanged.`

**步骤 5｜查状态**

`/rag status` → 关注 `files=4`、`chunks=10`、`vectorCoverage=100%`、`storageScope=project`、`Patches=OK`。

**步骤 6｜排除文档自污染**

`/rag exclude *学习教程*` → 确认 `excludePatterns` 含该项，再 `/rag prune` 清掉已入索引的教程块。

**步骤 7｜检索自检**

`/rag search 企业出海一件事的附件有几个` → 应命中 `yn-sw-chuhai-notice.md`。

**步骤 8｜注入自检（关键）**

在 docs 里放一条只有该文件知道的虚构事实，然后直接问 pi；若模型能答出并指明来源文件，说明**自动注入**这条链路是通的（这一步才真正验证"RAG 在对话里生效"，而前面几步只验证了"库里有数据"）。

**步骤 9｜维护**

`/rag clear` 清空；`/rag rebuild --force` 全量重建；`/rag prune` 清孤儿块。

---

## 13. 故障排查表

| 症状 | 最可能根因 | 处置 |
| --- | --- | --- |
| `Cannot read properties of undefined (reading 'bind')` | Node 22 加载 Node 24 的原生模块 | PATH 前置 Node 24，`/rag status` 看 `Runtime` |
| 命令跑完但 `.pi/settings.json` 没生成 | `better-sqlite3` / `sharp` 二进制下载失败 | 换 npmmirror 镜像重装 |
| 扩展装了但 `/rag` 命令不存在 | 目录不在 `trust.json` | 加入信任后重启，看 `trusted` 字段 |
| 模型下载卡住 / 超时 | Node fetch 不读系统代理 | 设 `HTTP(S)_PROXY` + `NODE_USE_ENV_PROXY=1`，先 `/rag warmup` |
| 中文查询命中 0 | FTS 仍是 `unicode61` | 看 `Patches`：DDL 含 `trigram`？否则 `rebuild --force` |
| 改动后又回到旧行为 | 升级覆盖了补丁 | `Patches=BROKEN` 即如此，重新打补丁 |
| 改了 `config.json` 不生效 | 文件带 BOM 或键名拼错 | 现在会告警；核对 `rag_status.ragConfig` |
| 检索命中但模型答不出 | 旧版注入 600 截断 | 0.5.0 窗口 900 + 截断标记；仍不足则缩小 `CHUNK_MAX_CHARS` |
| 检索到已删除文件的内容 | 库内孤儿块 | `/rag prune` |
| 新文件不被检索到 | 陈旧检查间隔未到 | `/rag refresh`，或调小 `ragStaleCheckMinutes` |
| 索引"消失了" | 存储作用域落到全局库 | 看 `storageScope` + `storagePath`，确认 cwd 在项目内 |
| `database is locked` | 多实例并发写 | 关掉其他实例；0.5.0 已开 WAL + `busy_timeout` |
| 分数全是 1.000 | 旧版 min-max 假满分 | 0.5.0 已改绝对分映射；分数仍全 1 说明补丁未生效 |
| 覆盖率低于 100% | 部分块嵌入失败 | 看 `missingVectors`，`/rag rebuild --force` 重嵌 |

---

## 14. 残余边界与限制

**第二轮补齐后仍然存在的边界，不要假设它比实际更强。**（已解决的 21 条见第 11 节，此处只列真实残留）

1. **中文句中 2 字词偏弱**：`trigram` 只索引 ≥3 字符 token；2 字词（"目标""附件"）只能靠 2-gram 兜底通道，而该通道仅在主计划 0 条时启用。查询里若 2 字词是关键限定，召回可能不足。
2. **短词 LIKE 兜底有成本**：短 ASCII 词走 `LIKE '%AI%'`，无索引，语料超 5000 块时会明显变慢。当前 10 块无感。
3. **中文 BM25 是"字面近似"不是"语义理解"**：滑窗 `OR` 提高召回，但也可能召回"含相同三元组但语义无关"的块；同义改写（"牵头单位" vs "负责部门"）主要依赖向量，而向量模型对中文偏弱。
4. **向量模型是英文模型**：`all-MiniLM-L6-v2` 对中文语义排序不稳；可换 `Xenova/paraphrase-multilingual-MiniLM-L12-v2`（同 384 维，表结构兼容，首次下载约 120 MB），换后必须 `rebuild --force`（E25 的模型自检会提示）。
5. **索引体积**：`trigram` 倒排条目远多于 `unicode61`，同语料约 2–3 倍；语料上万块时需关注磁盘与构建时间。
6. **无 OCR 能力边界仍在**：扫描版 PDF 抽不出文本（`isSparsePdfText` 可识别稀疏文本），需外部 tesseract；E22 只加了页数上限，没有提升识别率。
7. **P2 五条是"可见性"而非"解决"**：OCR 页数、单文件块数、版本迁移等仍然会发生，只是**会告警、可解释**，不是自动修复。
8. **补丁不持久**：`db.ts`、`search.ts` 等改动位于安装目录，升级/重装 `pi-local-rag` 会被覆盖（E17 只能让你立刻知道，不能自动恢复）。
9. **陈旧检查仍有延迟**：最长 `ragStaleCheckMinutes`（默认 60 分钟），新增文件不会立刻可检索。
10. **单机单库**：无权限隔离、无多用户并发语义；删除磁盘文件仍需 `prune`/`rebuild` 才能从库内移除。

---

## 15. 升级与回滚

**升级前（必做）**

```powershell
# 备份改造过的源文件
Copy-Item .pi\npm\node_modules\pi-local-rag\db.ts      $env:TEMP\bak-db.ts
Copy-Item .pi\npm\node_modules\pi-local-rag\search.ts  $env:TEMP\bak-search.ts
# 备份索引库
Copy-Item .pi\rag\rag.db  $env:TEMP\bak-rag.db
```

（本项目 0.5.0 的回滚材料已存放在会话 temp 目录 `...\conv_376170d3e7434baca0c80d92d777ecd8\temp\rollback\`：`rag_pre_v0.5.0.db`（改造前索引库）、`search.ts` / `db.ts` / `embed.ts` / `config.ts`（改造前源码）、`pi-test-学习教程.md.bak`（上一版教程）。）

**升级后（必查四件事）**

1. `rag_status` 的 `Patches` 是否三项 `OK`（trigram DDL / `buildFtsPlan` / `chunks_au`）；
2. `search.ts` 是否还有 `buildFtsPlan`、`chunks_au` 触发器是否存在；
3. `ragAlpha` 是否仍为 0.65、`excludePatterns` 是否仍含 `*学习教程*`；
4. `chunks=10`、`vectorCoverage=100%`、六题 top1 全中。

任一不满足即补丁被覆盖，重新应用后 `rebuild --force`。

**彻底回滚**

`/rag clear` → 用 `rollback\rag_pre_v0.5.0.db` 覆盖 `.pi\rag\rag.db` → 删除 `.pi\npm\node_modules\pi-local-rag` → 重装原版 → 恢复 `config.json`。
注意：回滚到 0.4.1 后旧库的 `chunks` 主键规则与 `chunks_au` 触发器均不存在，直接沿用新库会缺少 UPDATE 同步——**更稳的做法是回滚后 `/rag rebuild --force` 重建**，数据由 `docs/` 原文重新生成，不会丢内容。

---

## 16. 术语表

| 术语 | 含义 |
| --- | --- |
| pi | 本地 AI Agent CLI，本项目的宿主程序 |
| pi-local-rag | pi 的扩展，提供本地知识库检索（本项目为改造版 0.5.0） |
| FTS5 | SQLite 全文检索虚拟表 |
| `unicode61` | FTS5 默认分词器，按 Unicode 词边界切分，**不切中文** |
| `trigram` | FTS5 分词器，按连续 3 字符切分，对中文有效，索引更大 |
| 2-gram 兜底 | 主查询 0 结果时用连续 2 字符词项再检索一次 |
| BM25 | 关键词相关性打分，FTS5 内置 |
| 绝对分映射 | BM25 归一化不依赖当次候选池，避免假满分 |
| sqlite-vec / vec0 | SQLite 向量扩展，`vec0` 为向量虚拟表 |
| 嵌入（embedding） | 把文本映射为定长向量（此处 384 维） |
| mean pooling | 把 token 级向量平均成句向量 |
| hybrid 检索 | BM25 + 向量加权融合，权重由 `ragAlpha` 控制 |
| 自动注入 | 每轮对话前把检索结果作为隐藏消息塞进上下文 |
| `CHUNK_MAX_CHARS` | 单块字符上限，450 |
| `INJECT_MAX_CHARS` | 注入时单块字符上限，900 |
| `chunks_au` | 更新触发器，保证 FTS 与主表同步 |
| `ScanStats` | 文件扫描统计（扫描/黑名单/超限/编码失败） |
| `missingVectors` | 已入库但缺向量的块数 |
| `/rag prune` | 清理磁盘不存在的文件对应的孤儿块 |
| `content_rowid=rowid` | FTS 表与主表按 rowid 关联，配合触发器保持同步 |
| WAL | SQLite 预写日志模式，提升并发读写稳定性 |

---

## 附：一句话小结

**这个项目证明了：本地、离线、纯 SQLite 的 RAG 完全可用；但"能跑"和"中文查得准、出错不静默"之间隔着两类工作——第一轮是分词要对、查询构造要跟、权重往关键词一侧压；第二轮是所有边界都要有可见的失败方式，而不是默默给一个看起来对的错答案。**
*（内容由AI生成，仅供参考）*
*（内容由AI生成，仅供参考）*
