---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 789e14b4706465793b57d0a492c88907_d8d6094af70911f191f5525400f8a581
    ReservedCode1: DS4cCT9ZeB8fy09eaI358F+kMOz9QzeV918ounR8+DiRiuqA0iPm6nwn81AuyVDIc2xXxMr4ZOsHyQ65idRo+lfFtEPsVif+XOJfxcwXm61FE9s0I4ApAch4Uv3vBpfndRnAq+FI7wBjQ9D3o6dzrQSlAz1Yff4KnymnII3D1XiyeRp0HO1SS3ZMiF8=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 789e14b4706465793b57d0a492c88907_d8d6094af70911f191f5525400f8a581
    ReservedCode2: DS4cCT9ZeB8fy09eaI358F+kMOz9QzeV918ounR8+DiRiuqA0iPm6nwn81AuyVDIc2xXxMr4ZOsHyQ65idRo+lfFtEPsVif+XOJfxcwXm61FE9s0I4ApAch4Uv3vBpfndRnAq+FI7wBjQ9D3o6dzrQSlAz1Yff4KnymnII3D1XiyeRp0HO1SS3ZMiF8=
---

# RAG 中文档入库到问答的全流程操作步骤

本文面向实际操作者：把一篇新文档放进 `pi-test` 项目的本地知识库，然后通过问答拿到包含出处的事实性回答。全程使用 PowerShell，每一步都给出**具体命令、关键参数与期望输出**。文中涉及的具体数值均来自本机实测基线（2026-12-13），若你的环境与当前不同，以实际返回为准。

---

## 前置约定

| 项 | 值 |
| --- | --- |
| 工作区根目录 | `C:\Users\x\Downloads\pi-test` |
| pi Agent 主配置 | `C:\Users\x\.pi\agent\settings.json` |
| 信任列表 | `C:\Users\x\.pi\agent\trust.json` |
| 扩展源码位置 | `.pi\npm\node_modules\pi-local-rag\`（含 index.ts / chunking.ts / indexing.ts / search.ts / db.ts / embed.ts …） |
| 索引库 | `.pi\rag\rag.db`（约 1.7 MB，4 个物理文件 .db/.db-wal/.db-shm） |
| 语料目录 | `docs\`（4 篇中文测试文档，即 config.json 的 trackedPaths） |
| Node 运行时 | v24.x（必须 24，见下文） |

> 提示：`rag_status` 会实时显示 `storageScope=project`、`storagePath=C:\Users\x\Downloads\pi-test\.pi\rag`，可用来确认库落在本项目而非全局。

---

## 1. Node 版本准备与环境变量设置

### 1.1 锁定 Node 24

```powershell
$env:PATH = "C:\Program Files\nodejs;" + $env:PATH
node -v
```

**期望输出**：类似 `v24.20.0`。低于 24 时加载 `better-sqlite3` 会报 `Cannot read properties of undefined (reading 'bind')`——报错在 JS 层，根因是原生模块 ABI 不匹配。

### 1.2 代理环境变量（模型下载阶段必需）

Node 原生 fetch 不读系统代理，首次加载嵌入模型前必须显式注入：

```powershell
$env:HTTP_PROXY  = "http://127.0.0.1:7890"
$env:HTTPS_PROXY = $env:HTTP_PROXY
$env:NODE_USE_ENV_PROXY = "1"
```

**期望结果**：无报错即可。后续 `/rag warmup` 会主动走这套变量提前暴露问题，而不是等到第一次检索时莫名超时。

> 注：仅当网络不通时执行此步；离线复现可跳过。缓存位于 `.pi\npm\node_modules\@xenova\transformers\.cache\Xenova\all-MiniLM-L6-v2`，丢失后需重新下载。

---

## 2. 信任目录配置

pi 只加载「信任目录」下的项目级包。确认方式二选一：

```powershell
# 方式 A：读配置文件
Get-Content 'C:\Users\x\.pi\agent\trust.json'
```

**期望输出**：JSON 中出现 `"C:\\Users\\x\\Downloads\\pi-test": true`。

```powershell
# 方式 B：在 pi 会话内查 status
/rag status   # 看 trusted=true、resolvedBy="project"
```

本环境已满足（`trust.json` 里同时存在 `test` 和 `pi-test`）。如果缺失，编辑 `trust.json` 加入该项后重启 pi 会话再试。

---

## 3. 安装扩展

进入工作区根目录并执行项目级安装：

```powershell
cd C:\Users\x\Downloads\pi-test
$env:PATH = "C:\Program Files\nodejs;" + $env:PATH    # 保持 Node 24 生效
pi install npm:pi-local-rag -l                      # -l 表示 local（项目级）
Get-Content .\.pi\settings.json                     # 校验包清单
```

**期望输出**：`.pi\settings.json` 内容为 `{"packages":["npm:pi-local-rag"]}`。**注意**：这里改的是工作区内的 `settings.json`，不是 `C:\Users\x\.pi\agent\settings.json`（后者用于管理插件市场包，如 `@earendil-works/pi-ai`，与本扩展无关）。

若命令静默结束但目录不完整，通常是原生依赖（`sharp`、`better-sqlite3`）从 GitHub 拉取失败，换 npmmirror 镜像重装即可。

验证扩展是否生效：

```powershell
/rag status          # Patches 三项 OK、Runtime 显示 node vXX、trusted=true
ls .pi\npm\node_modules\pi-local-rag   # 应看到 index.ts db.ts search.ts 等源文件
```

**期望结果**：`Patches` 自检通过（trigram DDL / buildFtsPlan / chunks_au 触发器均 OK），否则补丁已被升级覆盖。

---

## 4. 首次索引 docs

```powershell
cd C:\Users\x\Downloads\pi-test
/rag index docs
```

**期望输出**：类似 `Indexed 4 files (10 chunks, embeddings generated). 0 unchanged.`

含义：扫描了 `docs\` 下全部语料，生成 10 个块、10 条向量。路径 `docs` 会自动追加进 `trackedPaths`（可在 `config.json` 中看到 `"trackedPaths":["...\\pi-test\\docs"]`）。重复运行同一目录会因 hash 跳过而很快完成（skipped 计数）。

---

## 5. 模型预热 warmup

首次入库前建议先让模型就绪：

```powershell
/rag warmup
```

**期望结果**：终端打印模型加载成功信息（含向量维度 384、warmup done）。失败时会打印代理与 `HF_ENDPOINT` 提示，便于定位网络问题。预热把模型拉进内存，之后每次对话自动注入都不会出现首问延迟。

---

## 6. rag status 自检验证

```powershell
/rag status
```

**期望关键字段**（对照下表逐项核对）：

| 字段 | 期望值 | 说明 |
| --- | --- | --- |
| `files` | `4` | 跟踪到的文档数 |
| `chunks` | `10` | 分块总数 |
| `vectorCoverage` | `100%` | 有向量的块占比 |
| `missingVectors` | `0` | 缺向量的块数 |
| `storageScope` | `project` | 作用域为本项目 |
| `storagePath` | `...\pi-test\.pi\rag` | 库的实际位置 |
| `Patches` | `OK`（三子项全过） | trigram DDL / buildFtsPlan / chunks_au |
| `Runtime.trusted` | `true` | 目录在信任列表中 |
| `resolvedBy` | `project` | 由项目级配置解析 |

任一异常都指向对应故障点（见第 10 节），不要跳过自检直接进入问答。

---

## 7. 检索：search / rag_query

两种方式入口，功能等价：

### 7.1 斜杠命令（面向人）

```powershell
/rag search 企业出海一件事的工作目标是什么
```

**期望输出**：命中 `yn-sw-chuhai-notice.md`，hybrid 分数 > 0.1（阈值由 `ragScoreThreshold=0.1` 控制）。典型片段：file / lines / tokens / bm25 / vector / hybrid / preview。

### 7.2 工具调用（面向 agent）

```json
{
  "tool": "rag_query",
  "arguments": {
    "query": "企业出海一件事的工作目标是什么",
    "limit": 5
  }
}
```

**期望输出**：同上结构，limit 默认 5（受 `ragTopK` 控制）。

两种方式的过滤阈值完全统一（旧版不一致现已修复），且都会经过 BM25（trigram）+ 向量加权混合排序。分数区间当前约为 0.2–0.76（绝对分映射消除假满分）。

---

## 8. 自动注入端到端验证（虚构事实测试）

这一步才真正验证「RAG 在对话里生效」，而非只验证「库里有数据」。

```powershell
# ① 往语料目录添加一条虚构事实（只有该文件知道的内容）
Add-Content -Path docs\supply-chain.md -Value "`n[TEST] 安全库存测试条目：本题唯一答案叫 X-FACTORY。"

# ② 重新索引（也可等新文件被陈旧检查自动刷新）
/rag index docs

# ③ 直接向 pi 提问
问："安全库存测试条目叫什么名字？相关文件是哪个？"
```

**期望结果**：回答中包含 `X-FACTORY` 这个虚构词，并且指明来源文件 `supply-chain.md`。这说明：检索 → 截断 → 隐藏消息 → 模型利用上下文作答这条链路完整打通。

完成后清理虚构条目，恢复原始语料：

```powershell
# 删除刚才添加的行（保留原文件其余部分）
(Get-Content docs\supply-chain.md).Where({ $_ -notmatch '\[TEST\]' }) | Set-Content docs\supply-chain.md
/rag rebuild --force   # 可选：重建以同步块数变化
```

---

## 9. 维护命令的使用时机

| 命令 | 何时使用 | 备注 |
| --- | --- | --- |
| `/rag rebuild [--force]` | 想强制重嵌所有跟踪文件；或怀疑向量错位、覆盖率下降时 | `--force` 清库重建，忽略 hash |
| `/rag prune` | 磁盘上某篇 docx/pdf 被删了，库里还留着它的块 | 幂等有计数输出，只删块不动磁盘 |
| `/rag clear` | 清空整个知识库，准备从零重建 | 配合回滚材料可彻底回到初始态 |
| `/rag exclude <pattern>` | 新增不想入索引的文件类型，如排除日志/临时文件 | `-pattern` 表示移除规则；当前 `*学习教程*` 就是用它加的 |
| `/rag untrack <path>` | 某个目录不再需要被索引 | 移除 trackedPaths 中的路径 |
| `/rag refresh` | 手动触发增量刷新（新丢进 docs 的文件立刻可搜） | 默认由陈旧检查每 60 分钟自动执行一次 |
| `/rag warmup` | 首次启动会话前，或怀疑模型未加载时 | 提前暴露代理/HF_ENDPOINT/HF_TOKEN 问题 |

**组合用法示例**（新增一批新文档后的标准流程）：

```powershell
cp D:\new-docs\*.md docs\           # 放入语料
/rag refresh                        # 增量更新，比 rebuild 快得多
/rag status                         # 核对 chunks 增加、vectorCoverage=100%
```

---

## 10. 故障排查要点

| 症状 | 最可能根因 | 处置顺序 |
| --- | --- | --- |
| `Cannot read properties of undefined (reading 'bind')` | Node 版本不对（PATH 里有 22.x） | `$env:PATH = "C:\Program Files\nodejs;" + $env:PATH`，`/rag status` 看 Runtime |
| 安装命令静默结束但 `.pi\settings.json` 没变 | 原生依赖二进制没下载到 | 换 npmmirror 镜像重装；检查 `better_sqlite3.node` 是否存在于 `build\Release\` |
| 装上了但 `/rag` 命令不存在 | 目录不在 trust.json | 加入信任后重启；看 `trusted` 字段 |
| 中文查询命中 0 | FTS 仍是 unicode61 | 看 `Patches`：DDL 是否含 `trigram`；不含则 `/rag rebuild --force` |
| 改动后又回到旧行为 | 升级覆盖了补丁 | `Patches=BROKEN` 即如此，需重新打补丁后再 `rebuild --force` |
| 改了 config.json 不生效 | 文件带 BOM 或键名拼错 | 0.5.0 会打印 stderr 告警；用 `[IO.File]::WriteAllText($p,$j,[Text.UTF8Encoding]::new($false))` 重写 |
| 检索命中但模型答不出 | 注入窗口太小导致截断 | 窗口已从 600 提到 900；仍不足则缩小 CHUNK_MAX_CHARS |
| 检索到已删文件的内容 | 库内有孤儿块 | `/rag prune` |
| 新文件不被检索到 | 陈旧检查间隔未到 | `/rag refresh`，或调小 `ragStaleCheckMinutes` |
| 索引“消失了” | 存储作用域落到全局库 | 看 `storageScope` + `storagePath`，确认 cwd 在项目内 |
| database is locked | 多实例并发写 | 关掉其他实例；0.5.0 已开 WAL + busy_timeout |
| 分数全是 1.000 | 旧版 min-max 假满分 | 0.5.0 已改绝对分映射；仍全 1 说明补丁未生效 |
| 覆盖率低于 100% | 部分块嵌入失败 | 看 missingVectors，`/rag rebuild --force` 重嵌 |

**排查口诀**：先看 `storageScope/storagePath`（库在哪）→ 再看 `Patches`（补丁还在不在）→ 最后看检索逻辑。

---

## 附录：常用命令速查表

```powershell
# 环境
$env:PATH = "C:\Program Files\nodejs;" + $env:PATH ; node -v
$env:HTTP_PROXY="http://127.0.0.1:7890"; $env:HTTPS_PROXY=$env:HTTP_PROXY; $env:NODE_USE_ENV_PROXY="1"

# 核心链路
pi install npm:pi-local-rag -l                          # 安装
/rag warmup                                             # 预热模型
/rag index docs                                         # 建索引
/rag status                                             # 自检
/rag search <query>                                     # 检索
/rag rebuild --force                                    # 重置重建
/rag clear                                              # 清空库
```

完整链路讲解（四条链路、改造细节、回归基线、术语表）见 [docs\pi-test-学习教程.md](pi-test-学习教程.md)。
*（内容由AI生成，仅供参考）*
