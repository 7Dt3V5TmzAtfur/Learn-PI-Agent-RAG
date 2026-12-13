# pi install npm:pi-local-rag：给 Pi 装一个本地 RAG

这条目标项只有一行命令，但它背后是 Pi 的「包」机制和一个很有代表性的第三方扩展。本文围绕两件事展开：**这条命令到底做了什么**（Pi 包的安装、来源与安全），以及**装完之后你手里多了什么**（pi-local-rag 的用法与原理）。摸底表单你没作答，我按「借这个包学会 Pi 包通用机制、RAG 从零讲起」的默认路线组织；如果你只想快速用起来，直接跳到第三节的命令速查即可。

## 一、一条命令背后：pi install 做了什么

```bash
pi install npm:pi-local-rag
```

拆开看这行命令的三个部分：

- `pi install`：Pi 的包管理子命令。Pi 包（package）是分发扩展、技能、提示词模板、主题的**基本单位**——一个包可以把好几样资源打包一起发。
- `npm:` 前缀：声明来源。官方支持四种：`npm:`（npm registry）、`git:`（如 `git:github.com/user/repo@v1`）、直接给 URL（按 git 处理）、本地路径（`./local-package`，不复制、原路径加载）。pi-local-rag 两种装法都支持。
- 包名 `pi-local-rag`：发布在 npm 上的社区包，当前版本 0.4.1，MIT 许可，作者 kowssari，体积约 93 KB。

装到哪了？分三种情况，这是第一个要分清的点：

<div class="my-5 grid grid-cols-3 gap-4"><div class="border border-line bg-card px-4 py-3.5"><div class="text-[0.74em] text-ink-faint">默认（个人级）</div><div class="mt-1 text-[1.02em] font-semibold text-seal">~/.pi/agent/settings.json</div><div class="mt-1 text-[0.78em] leading-snug text-ink-soft">写入你的个人配置，所有项目都能用</div></div><div class="border border-line bg-card px-4 py-3.5"><div class="text-[0.74em] text-ink-faint">--local（项目级）</div><div class="mt-1 text-[1.02em] font-semibold text-ink-strong">.pi/settings.json</div><div class="mt-1 text-[0.78em] leading-snug text-ink-soft">只对这个项目生效；需项目信任后才加载</div></div><div class="border border-line bg-card px-4 py-3.5"><div class="text-[0.74em] text-ink-faint">-e（试用）</div><div class="mt-1 text-[1.02em] font-semibold text-ink-strong">~/.pi/agent/tmp/extensions/</div><div class="mt-1 text-[0.78em] leading-snug text-ink-soft">只跑这一次，不写配置；适合先试试看</div></div></div>

一个工程细节值得知道：**如果某个已配置的包在启动时装不上**（比如 npm 连不上 registry），Pi 会**警告、跳过它的资源、继续运行**，下次启动或 `/reload` 时再试。所以装了新包却没见生效时，先看启动时有没有这类警告。

## 二、安全：为什么官方要你「装前先读源码」

这是本站最重要的一节。Pi 包的清单里写着 `"extensions": ["./index.ts"]`——**扩展是 TypeScript 代码，和 Pi 跑在同一个进程里**，拥有和你启动 Pi 的那个操作系统账号完全相同的权限。官方文档的原话是「Packages can execute extension code and can include skills that instruct the model to run programs. Review third-party package source before installing it.」

<div class="my-5 border border-line border-l-4 border-l-warn bg-sunken/60 px-5 py-3.5"><div class="flex items-center gap-2"><span class="h-1.5 w-1.5 rounded-full bg-warn"></span><span class="text-[0.78em] font-semibold tracking-widest text-warn">安全边界 · Pi 包不是浏览器扩展</span></div><p class="mt-1.5 mb-0 text-[0.88em] leading-relaxed text-ink">浏览器扩展有沙箱，<strong>Pi 包没有</strong>。一个恶意包可以读你的 SSH 密钥、改你的 shell 配置、把数据发到任何地方。所以装第三方包前：①看它的 manifest 声明了哪些资源；②至少通读入口文件（这里就是 index.ts）；③不确定就先用 `pi -e npm:pi-local-rag` 试用，或在一个无关紧要的目录里试。</p></div>

## 三、装完之后：pi-local-rag 是什么、怎么用

一句话：它给 Pi 加了一条**完全本地运行的检索管线**——把你的文件切块、向量化、存进 SQLite，之后每轮对话前自动把相关片段塞进上下文。零云依赖，离线可用。

### 先补一块：RAG 是什么

你已经掌握上下文窗口的概念，这里直接接着讲。模型有两类「不知道」：一类是训练之后才发生的事，另一类是**你的私有资料**——你的项目代码、笔记、文档，模型从没见过。RAG（检索增强生成）的思路很朴素：

<div class="my-5 flex items-stretch justify-between gap-2 border border-line bg-sunken/40 p-3.5 text-[0.84em]"><div class="flex-1 bg-card p-3 border border-line"><div class="text-[0.72em] text-ink-faint tabular-nums">STEP 01</div><div class="mt-0.5 font-semibold text-ink-strong">建索引</div><p class="mt-1 mb-0 text-[0.88em] leading-snug text-ink-soft">文件切块、算嵌入向量、存库</p></div><div class="flex items-center text-ink-faint px-1">→</div><div class="flex-1 bg-card p-3 border border-line"><div class="text-[0.72em] text-ink-faint tabular-nums">STEP 02</div><div class="mt-0.5 font-semibold text-ink-strong">检索</div><p class="mt-1 mb-0 text-[0.88em] leading-snug text-ink-soft">用你的提问去索引里找最相关的几块</p></div><div class="flex items-center text-ink-faint px-1">→</div><div class="flex-1 bg-card p-3 border border-seal/50"><div class="text-[0.72em] text-seal tabular-nums">STEP 03</div><div class="mt-0.5 font-semibold text-ink-strong">注入</div><p class="mt-1 mb-0 text-[0.88em] leading-snug text-ink-soft">把这几块附在提示词后面一起发给模型</p></div></div>

关键在 STEP 01 的「嵌入」：把每段文本变成一个 384 维向量（本包用的是 Xenova/all-MiniLM-L6-v2，约 23 MB，首次下载后完全离线），语义相近的文本向量距离也近。于是「找相关内容」变成了「找距离近的向量」——这是纯几何问题，不需要模型参与。

### 命令速查

装好后 Pi 的 `/` 菜单里会多出一组 `/rag` 命令（每个子命令都有 Tab 补全）：

| 命令 | 做什么 |
| --- | --- |
| `/rag index <path>` | 索引文件或目录；路径自动加入追踪列表 |
| `/rag search <query>` | 混合检索（BM25 + 向量），显示片段与得分 |
| `/rag status` | 索引统计、配置、存储路径与范围 |
| `/rag rebuild [--force]` | 重走追踪路径全部重建；`--force` 清库绕过哈希缓存 |
| `/rag refresh` | 增量刷新，只处理新增/改动的文件 |
| `/rag exclude <pattern>` | 加 gitignore 风格的排除规则，如 `/rag exclude dist/` |
| `/rag on` / `/rag off` | 开关自动注入 |
| `/rag clear` | 清空索引（追踪路径保留） |

一个典型流程：

```text
/rag index ~/code/my-app      ← 首次索引：412 文件、1847 块、约 38 秒
/rag status                    ← 看一眼存储位置和配置
/rag search "webhook 签名验证"  ← 手动查一下，验证检索质量
（之后正常用 Pi，每轮自动注入相关片段）
```

除命令外，它还向模型注册了三个**可直接调用的工具**：`rag_index`、`rag_query`、`rag_status`——回忆第三站：工具就是往模型「点菜」的菜单里加几项，模型判断需要时会自己调。

## 四、三个设计亮点：这份扩展为什么值得读源码

pi-local-rag 不只是「能用」，它的几个设计恰好把前几站学的机制用活了：

**亮点一：混合检索的融合公式。**搜索得分是 `alpha × BM25 + (1-alpha) × 余弦相似度`，默认 `alpha=0.4`。BM25 是关键词匹配（FTS5 提供），向量是语义匹配——两路各有所长：搜精确函数名时 BM25 强，搜「那段处理支付的逻辑」时向量强。首个查询词命中文件名还有 1.5× 加权。这正是「混合」的价值所在。

**亮点二：自动注入挂在 before_agent_start 钩子上，且 KV-cache 友好。**回忆第三站：一次请求 = system prompt + 历史 + 新消息。pi-local-rag 在每轮开始前把检索到的片段作为一条 `customType: "rag"` 的隐藏消息附在用户提示词**后面**——这样 system prompt 和历史部分保持不变，provider 的 KV 缓存可以复用，省时省钱。这是对上下文组装机制的精准利用。

**亮点三：存储位置的三级解析。**索引数据存在 `rag.db`（SQLite，WAL 模式，加载 FTS5 + sqlite-vec 扩展）。解析顺序：①环境变量 `$PI_RAG_DIR` 显式指定最优先；②从当前目录向上找已存在的 `.pi/rag/`（到 $HOME 之前停）；③都找不到就用全局 `~/.pi/rag/`。所以不同项目默认各有各的索引，不会互相污染——`/rag status` 会告诉你当前解析到了哪一级。

另外两个实用细节：索引超过 24 小时会**在下一轮对话前自动后台刷新**（每小时最多检查一次）；扫描版 PDF 可以走 OCR 兜底，但需要系统装有 `pdftoppm` + `tesseract`（macOS：`brew install poppler tesseract tesseract-lang`），没装就静默跳过。

<div class="my-5 border border-line bg-card overflow-hidden"><div class="px-5 py-3.5"><span class="bg-seal/10 px-1.5 py-0.5 text-[0.72em] font-semibold text-seal">快问快答 · 概念自检</span><p class="mt-2 mb-0 text-[0.9em] font-semibold text-ink-strong">你的队友说：「RAG 自动注入开了之后，每次请求的 token 消耗都变多了，应该关掉。」他的说法对吗？应该怎么权衡？</p></div><div class="border-t border-dashed border-line bg-sunken/60 px-5 py-3 text-[0.84em] leading-relaxed text-ink-soft"><strong class="text-ok">✓ 答案：前半句对，结论未必。</strong>注入确实增加每轮输入 token（默认 topK=5 个片段）。但换来的是模型不必反复用 read 工具翻文件——那是几十个 turn 的工具调用开销。对代码库问答这类任务，RAG 通常省得多、花得少。权衡手段就是调 `ragTopK`、`ragScoreThreshold`（默认 0.1），或者对无关项目直接 `/rag off`。</div></div>

## 五、下一步

- 想读它的源码？装完后在 `~/.pi/agent/npm/` 下能找到安装目录，入口就是 manifest 声明的 `index.ts`——正好当第五站的实练材料；
- 想自己写一个这样的扩展？进 [TypeScript 扩展开发](moji:learn?at=Pi%20Coding%20Agent%20入门 "第五站：注册工具、挂事件钩子——pi-local-rag 用的正是这些机制");
- 想系统了解 Pi 包怎么打包分发？读官方 Packages 文档的「Create a package」一节，manifest 写法和你今天看到的 `"extensions": ["./index.ts"]` 一模一样。

## 📚 参考资料与权威来源

#[{"type":"web","url":"https://pi.dev/packages/pi-local-rag","title":"pi-local-rag 包详情页（pi.dev）"}]
#[{"type":"web","url":"https://pi.dev/docs/latest/packages","title":"Pi Packages 官方文档"}]
