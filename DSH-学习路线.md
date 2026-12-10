# DeepSeek Harness 深度学习与复刻路线

> 目标读者：想"吃透逻辑、最后能自己从零写一套同类 agent harness"的开发者。目标产出不是"看懂了这个项目"，而是"我能独立复现它的核心机制，并能解释每个设计为什么是这样"。

> 版本锚点：`package.json` 版本 `0.2.3-alpha.4`，仓库根 `D:\StoreDevelopmentSoft\gitcode\deepseek-harness`。

> 关于文档语言：本仓库 `docs/`、各个包的 `README`、`.agents/notes/` 几乎都是**中英成对**的（`foo.md` / `foo.zh.md`）。**先读中文版建立直觉，再回英文版校准术语**，这是本项目最高性价比的阅读方式。

---

## 目录

- [0. 先看结论：这个项目到底是什么](#0-先看结论这个项目到底是什么)
- [1. 全景地图：三层结构与关键数字](#1-全景地图三层结构与关键数字)
- [2. 学习总路线（12 周）](#2-学习总路线12-周)
- [3. 阶段 0：环境准备（0.5 天）](#3-阶段-0环境准备05-天)
- [4. 阶段 1：Cordis 心智模型（3 天）](#4-阶段-1cordis-心智模型3-天)
- [5. 阶段 2：主链路吃透（2 周）—— 最高优先级](#5-阶段-2主链路吃透2-周-最高优先级)
- [6. 阶段 3：能力 seam（2 周）](#6-阶段-3能力-seam2-周)
- [7. 阶段 4：装配与启动（1 周）](#7-阶段-4装配与启动1-周)
- [8. 阶段 5：远程与 UI（1.5 周）](#8-阶段-5远程与-ui15-周)
- [9. 阶段 6：持久化与演进（1 周）](#9-阶段-6持久化与演进1-周)
- [10. 阶段 7：复刻计划（毕业设计，4-8 周）](#10-阶段-7复刻计划毕业设计4-8-周)
- [11. 阅读技巧与调试手段](#11-阅读技巧与调试手段)
- [12. 避坑清单](#12-避坑清单)
- [13. 附录](#13-附录)

---

<a id="0-先看结论这个项目到底是什么"></a>
## 0. 先看结论：这个项目到底是什么

一句话：**DeepSeek Harness（dsh）是一个"所有东西都是插件"的编码 Agent 运行时**——模型适配器、工具注册表、会话日志、甚至 agent 主循环本身，都是挂在同一个 Cordis 上下文里的插件，可以从配置里替换。

这带来一个和大多数 Agent 框架截然不同的设计后果：

- **没有"核心源码"可以打补丁。** 想加行为，你是"在既有插件旁边再挂一个插件"，而不是去改主循环。
- **一切注册都是可撤销的副作用（effect）。** 插件卸载时，它贡献的工具、提示词段、事件监听会一起回滚，所以热重载和 teardown 是天然安全的。
- **日志是唯一真相。** 凡是模型能看见的东西，必须先落进会话日志；重启、分叉、迁移、UI 回放全部从日志推导。

如果你只记住这三条，后面所有代码都只是它们的展开。

> 必读第一篇：[docs/architecture.md](docs/architecture.md)（中文：[docs/architecture.zh.md](docs/architecture.zh.md)）。这份文档只有 177 行，但它是整个仓库的"装配图纸"，建议在阶段 2 之前反复读三遍。

---

<a id="1-全景地图三层结构与关键数字"></a>
## 1. 全景地图：三层结构与关键数字

### 1.1 三层结构

| 层 | 是什么 | 目录 | 你需要多深 |
|---|---|---|---|
| **框架层** | Cordis：插件、服务、类型化事件、可逆副作用 | `vendor/cordis/` | 必须精通（否则后面全是天书） |
| **运行时层** | Harness 本体：主循环、会话、工具、LLM、各种能力 seam | `packages/` | 必须吃透主链路 + 2-3 个 seam |
| **产品层** | CLI / Web / Desktop / Python SDK / ACP 四种外壳 | `apps/`、`python/` | 理解装配方式即可，不用全实现 |

### 1.2 关键数字（帮你建立"规模感"，避免一上来就想全读完）

| 维度 | 数量 | 说明 |
|---|---|---|
| 包分组 | 56 | `packages/<group>/` |
| npm 包 | 435 | `packages/<group>/<pkg>/package.json` |
| 子系统参考页 | 74 | `docs/subsystems/*.md` |
| 顶层设计文档 | 24 | `docs/*.md`（另有同等数量的 `.zh.md`） |
| Cookbook 步骤指南 | 14 | `docs/cookbook/*.md` |
| Cordis 教程章节 | 7 | `docs/cordis-tutorial/01-first-plugin.md` … `07-into-the-harness.md` |
| 内置工具 | ~39 | 见 [docs/tool-catalog.md](docs/tool-catalog.md) |
| 会话快照用例 | 241 | `snapshots/session/` |
| Web 快照用例 | 85 | `snapshots/web/` |
| 预置 profile | 5 | `web` / `headless` / `sdk` / `sdk-minimal` / `acp`（另有桌面端保留的 `desktop`） |

**重要判断：435 个包里，真正构成"核心逻辑"的不到 20 个。** 剩下的绝大多数是能力 seam 的具体 provider、UI 模块、实验特性、连接器。复刻时不要线性啃包，要按链路啃。核心 6 个包见下面这张表：

| 包 | 拥有什么 | 关键 `ctx` 键 |
|---|---|---|
| `packages/core/session` | `SessionEvent` 定义；append-only 日志与内存存储 | `ctx.sessions` / `ctx.sessionData` |
| `packages/core/system-prompt` | 提示词分段与工具 schema 的装配 | `ctx.systemPrompt` |
| `packages/core/tools` | 作用域化的工具注册表 + 带守卫的执行管线 | `ctx.tools` |
| `packages/core/agent` | `Agent` 接口、活的注册表、`agent/*` 事件 | `ctx.agents` |
| `packages/core/agent-loop` | 实现该接口的默认驱动器（真正干活的地方） | `ctx.agentLoop` |
| `packages/llm/llm` | 消息/流词汇表 + 适配器 seam | `ctx.llm` |

---

<a id="2-学习总路线12-周"></a>
## 2. 学习总路线（12 周）

按每天 1.5–2 小时估算。**阶段 2 是最重要的，宁可多花一周也不要跳过。**

```mermaid
flowchart LR
  A["阶段0<br/>环境"] --> B["阶段1<br/>Cordis"]
  B --> C["阶段2<br/>主链路"]
  C --> D["阶段3<br/>能力 seam"]
  D --> E["阶段4<br/>装配启动"]
  E --> F["阶段5<br/>远程与 UI"]
  F --> G["阶段6<br/>持久化"]
  G --> H["阶段7<br/>自研复刻"]
```

| 阶段 | 主题 | 时间 | 产出验收 |
|---|---|---|---|
| 0 | 环境准备 | 0.5 天 | `pnpm run typecheck` 通过 |
| 1 | Cordis 心智模型 | 3 天 | 自己写的插件能被 loader 加载、能热重载 |
| 2 | 主链路（一轮 turn） | 2 周 | 能对着一张白纸画出 turn/step 全流程并解释每个事件 |
| 3 | 能力 seam | 2 周 | 能自己加一个 seam（定义+provider+consumer 三角色） |
| 4 | 装配与启动 | 1 周 | 能读懂 `--dump-config` 输出，能改 profile 换 provider |
| 5 | 远程与 UI | 1.5 周 | 能说出一次点击从 React 到服务端再回来的完整路径 |
| 6 | 持久化与演进 | 1 周 | 能手写一个小脚本解析 `session.v4.jsonl` 并还原对话 |
| 7 | 复刻 | 4–8 周 | 自己的 mini-harness 跑通 M0–M4 里程碑 |

---

<a id="3-阶段-0环境准备05-天"></a>
## 3. 阶段 0：环境准备（0.5 天）

### 3.1 硬性版本要求

| 项 | 要求 | 你本机实测 | 结论 |
|---|---|---|---|
| Node.js | `^24.22.3 \|\| >=26.13.1`（`package.json` 的 `engines`） | `v22.14.0` | **不满足，必须升级到 Node 24** |
| pnpm | `11.28.5`（`packageManager` 字段） | 未安装（`pnpm` 不在 PATH） | 用 `corepack enable` 装上 |
| Git | 任意较新版本 | `2.49.0` | 满足 |
| 依赖 | 需要 `node_modules` | **不存在**，仓库还没 `pnpm install` | 必须先装 |

> 上表里三行"不满足"就是这个 checkout 最容易卡住的地方：**Node 版本不对 + pnpm 未安装 + 从未装依赖**。先解决再谈读代码。

### 3.2 操作清单

```sh
# 1) 装 Node 24（用 nvm-windows / fnm / volta 任选，装完确认版本）
node --version      # 期望 v24.x

# 2) 启用 corepack 并装依赖（仓库用 pnpm@11.28.5）
corepack enable
pnpm --version      # 期望 11.28.x

cd D:\StoreDevelopmentSoft\gitcode\deepseek-harness
pnpm install

# 3) 验收：类型检查通过
pnpm run typecheck
```

再补三个"能跑起来"的验收：

```sh
# 看你的机器实际会启动哪棵插件树（不启动服务，只打印）
pnpm run dsh --profile web --dump-config

# 无头跑一个任务（需要 DEEPSEEK_API_KEY 或已登录账号）
pnpm run dsh --profile headless "用一句话介绍你自己"

# 起 Web 界面（默认 http://127.0.0.1:3080）
pnpm run start:web
```

### 3.3 需要知道的环境变量

| 变量 | 作用 |
|---|---|
| `DEEPSEEK_API_KEY` | 真实模型调用（无 key 时 e2e 用例自动跳过） |
| `DEEPSEEK_BASE_URL` | 指向兼容端点（也是接 mock server 的入口） |
| `DSH_HOME` | Harness 数据根目录，默认 `~/.dsh`；存 `profiles/`、`sessions/`、`skills/`、`storages/`、`attachments/` 和 `.credentials.yaml` |
| `DSH_CONTEXT_WINDOW` | 模型目录里没有的模型使用的兜底上下文窗口 |
| `DSH_GATE_CONCURRENCY` | 构建并发度（内存吃紧时设 `1`） |

### 3.4 常用命令速查

| 目的 | 命令 |
|---|---|
| 只编译产物 | `pnpm run build:artifacts` |
| 检查测试/脚本的类型 | `pnpm run build:check`（须在 `build:artifacts` 之后） |
| 单元测试 | `pnpm run test` |
| 会话快照（无需 key） | `pnpm run test:snapshot` |
| 真实 API e2e | `pnpm run test:e2e` |
| 文档门禁 | `pnpm run doc-sync` |
| 起 mock 模型服务 | `pnpm run mock:llm` |
| 带 inspector 插件起 Web | `pnpm run demo:inspector` |

---

<a id="4-阶段-1cordis-心智模型3-天"></a>
## 4. 阶段 1：Cordis 心智模型（3 天）

> **不要跳过这一章。** 这个仓库 90% 的"看不懂"都源于没建立 Cordis 的世界观。

### 4.1 阅读顺序（严格按此顺序）

1. [docs/cordis-primer.md](docs/cordis-primer.md) —— 600 词的浓缩版，先整体过一遍（中文：[docs/cordis-primer.zh.md](docs/cordis-primer.zh.md)）
2. [docs/cordis-tutorial/index.md](docs/cordis-tutorial/index.md) + 第 1–7 章
3. [docs/cordis-api/context.md](docs/cordis-api/context.md)、[docs/cordis-api/service.md](docs/cordis-api/service.md)、[docs/cordis-api/events.md](docs/cordis-api/events.md)、[docs/cordis-api/fiber.md](docs/cordis-api/fiber.md) —— 查漏补缺用

教程第 7 章 [07-into-the-harness.md](docs/cordis-tutorial/07-into-the-harness.md) 尤其重要：它把"自己写的插件"直接挂到真实的 `ctx.tools` 上，是**框架层到运行时层的桥**。

### 4.2 必须吃透的 7 个概念

| # | 概念 | 一句话解释 | 在本项目的体现 |
|---|---|---|---|
| 1 | **Plugin** | 一个对象（或函数）实现 `apply(ctx)`，可带 `inject` | 每个 `packages/*/*/src/index.ts` 的默认导出 |
| 2 | **Context** | 服务的仓库，用 `ctx.<key>` 取服务 | `ctx.tools`、`ctx.llm`、`ctx.sessions` |
| 3 | **Service** | 占住一个 `ctx.<key>` 的类，声明生命周期 | `class AgentLoop extends Service` |
| 4 | **inject** | 声明依赖哪些服务，Cordis 自动等它就绪 | 解决加载顺序，不用手工编排 boot 序列 |
| 5 | **Event（5 种模式）** | `emit` / `waterfall` / `parallel` / `serial` / `bail` | 见下表 |
| 6 | **effect / disposer** | 一切注册都是可撤销副作用 | `ctx.effect()`、`ctx.on()` 返回值 |
| 7 | **waterfall** | 环绕中间件，监听器**必须**调 `next()` 才能委托下去 | `agent/pre-step`、`agent/request`、`llm/stream`、`tools/*` |

**五种事件模式对照表**（务必背下来，读代码时会反复用到）：

| 模式 | 是否 await | 顺序 | 有返回值 | 语义 |
|---|---|---|---|---|
| `emit` | 否 | 注册顺序 | 无 | 纯观察 |
| `waterfall` | 否 | 注册顺序 | 有 | 环绕中间件，`next()` 委托 |
| `parallel` | 是 | 并发 | 无 | 全部并发观察 |
| `serial` | 是 | 注册顺序 | 有 | 串行，可累积决定 |
| `bail` | 否 | 注册顺序 | 有 | 第一个返回非空者短路 |

### 4.3 动手练习（照做，别只读）

1. 按教程在 `tmp/cordis-tutorial/` 建草稿目录（`tmp/` 已 gitignore，不污染仓库）。
2. 写第 1 章的 hello 插件，跑 `node --import tsx ../../vendor/cordis/bin.js`。
3. 写第 3 章的服务插件，用 `declare module '@deepseek-ai/cordis'` 声明自己的 `ctx.greeter`——**这是本项目所有服务声明的标准姿势**。
4. 写第 4 章的事件插件，故意不调 `next()`，观察 waterfall 被短路。
5. 写第 6 章，改 `cordis.yml` 触发 HMR，观察插件卸载时副作用如何回滚。
6. 第 7 章：写一个 `greet` 工具挂到真实 `ctx.tools` 上。

### 4.4 自测问题

- 为什么 Cordis 不需要"先启动 A 再启动 B"的显式编排？
- 一个监听器在 waterfall 里直接 `return` 而没调 `next()`，会发生什么？这在本项目里是 bug 还是设计？
- `ctx.effect()` 和 `ctx.on()` 返回的 disposer 什么时候执行？如果 teardown 顺序重要，该怎么组织？
- 为什么"注册必须是可逆副作用"对一个要热重载的 agent 运行时是刚需？

---

<a id="5-阶段-2主链路吃透2-周-最高优先级"></a>
## 5. 阶段 2：主链路吃透（2 周）—— 最高优先级

这一阶段结束后，你应该能**在白纸上画出"用户发一句话 → 模型流式回复 → 调工具 → 再回复 → 结束"的全过程**，并说出每一步落在哪个包的哪一行。

### 5.1 先读文档，再读代码（顺序不能反）

| 顺序 | 文档 | 读它为了拿到什么 |
|---|---|---|
| 1 | [docs/architecture.md](docs/architecture.md) | 装配图纸：profile/bundle、核心包表、事件三域、turn flow |
| 2 | [docs/agent-lifecycle.md](docs/agent-lifecycle.md) | 时序图：一轮 turn 的完整泳道 |
| 3 | [docs/subsystems/core.md](docs/subsystems/core.md) | 主链路 6 个包的逐包职责、`AgentHandle`、拦截决策 |
| 4 | [docs/subsystems/session.md](docs/subsystems/session.md) | `SessionEventMap` 全量事件目录、`deriveMessages()` |
| 5 | [docs/subsystems/llm-streaming.md](docs/subsystems/llm-streaming.md) | `Message`/`ContentBlock`/`StreamChunk` 词汇、适配器契约 |
| 6 | [docs/subsystems/tools.md](docs/subsystems/tools.md) | `ToolDefinition` 全字段、schema DSL、执行管线 |
| 7 | [docs/subsystems/system-prompt.md](docs/subsystems/system-prompt.md) | 提示词分段与协作式装配 |
| 8 | [packages/core/agent-loop/README.md](packages/core/agent-loop/README.md) | 最详细的实现说明：step 做什么、失败与取消 |

### 5.2 代码地图（按阅读顺序）

> ⚠️ 下面的行号是当前 checkout 的快照，**会随版本漂移**。养成"用符号名搜索而不是记行号"的习惯（`grep` 工具或 `Select-String`）。

| 阅读序 | 文件 | 关键锚点 | 读懂什么 |
|---|---|---|---|
| 1 | [packages/core/session/src/types.ts](packages/core/session/src/types.ts) | `SessionEventMap` ≈ L274 | 会话事件全量定义（本项目最该先看的一张表） |
| 2 | [packages/core/session/src/session.ts](packages/core/session/src/session.ts) | `deriveMessages()` ≈ L223 | 日志 → 模型历史 的投影函数 |
| 3 | [packages/core/session/src/surface.ts](packages/core/session/src/surface.ts) | `deriveEventMessage`、`SessionSurface` | 事件 → 消息的折叠规则 |
| 4 | [packages/llm/llm/src/types.ts](packages/llm/llm/src/types.ts) | `StreamChunk` ≈ L496 | 流式协议的唯一真相 |
| 5 | [packages/llm/llm/src/index.ts](packages/llm/llm/src/index.ts) | `abstract class LlmAdapter` ≈ L190 | 适配器 seam 定义 |
| 6 | [packages/core/tools/src/contracts.ts](packages/core/tools/src/contracts.ts) | `ToolDefinition` ≈ L57 | 工具契约 |
| 7 | [packages/core/tools/src/schema.ts](packages/core/tools/src/schema.ts) | `defineTool` ≈ L559 | 类型推导 + 参数校验 |
| 8 | [packages/core/tools/src/events.ts](packages/core/tools/src/events.ts) | `tools/pre-execute` / `tools/execute` / `tools/post-execute` / `tools/result` | 四个扩展点 |
| 9 | [packages/core/tools/src/pipeline.ts](packages/core/tools/src/pipeline.ts) | `waterfall(carrier, 'tools/pre-execute', …)` ≈ L314 | 守卫管线实现 |
| 10 | [packages/core/system-prompt/src/index.ts](packages/core/system-prompt/src/index.ts) | `class SystemPrompt` ≈ L488 | 分段装配 |
| 11 | [packages/core/agent/src/index.ts](packages/core/agent/src/index.ts) | `AgentHandle` ≈ L194、`AgentRegistry` ≈ L291 | 活体 agent 注册表 |
| 12 | [packages/core/agent-loop/src/index.ts](packages/core/agent-loop/src/index.ts) | `class AgentLoop` ≈ L284 | 工厂 + 插件入口 |
| 13 | [packages/core/agent-loop/src/agent.ts](packages/core/agent-loop/src/agent.ts) | `ReactLoopAgent` ≈ L111 | **整个项目的心脏** |
| 14 | [packages/core/agent-loop/src/inbox.ts](packages/core/agent-loop/src/inbox.ts) | inbox 投影 | 排队、抢占、唤醒 |

`ReactLoopAgent` 内部方法阅读顺序（这是本阶段的核心任务）：

| 方法 | 位置（约） | 作用 |
|---|---|---|
| `wakeDriver()` | L232 | 唤醒驱动器（真正启动工作） |
| `kick()` | L271 | 驱动器主循环：反复 `turn()` |
| `preStep()` | L286 | 领取输入 + 组装请求前决策 |
| `turn()` | L315 | 一个 turn：claim 输入 → 组装配 → 进 step |
| `step()` | L423 | 一个 step：请求 → 流式 → 工具 → 结果 |
| `tools.execute({...})` | L572 | 把工具调用交给工具管线 |
| `prepareRequest()` | L595 | 绑定适配器、处理取消 |
| `buildRequest()` | L638 | 构造不可变请求、冻结身份 |

### 5.3 一轮 turn 到底发生了什么（把这段抄下来，对着代码走一遍）

```text
turn/start
  领取 next-step 输入 + 一条排队消息
  快照模型选择；捕获 ToolStep；装配 system sections + 工具 schema
  -> agent/pre-step（waterfall，可 accept / rewrite / reject）
       reject 或首个 enter 被重写成空 -> 不开 step，直接结束 turn
     step/start
     agent/request（waterfall）-> prepareCall（取消时不提交 system/user）
     提交 system/message 与 user/message；压缩后重建 system 头
     记录 request/header、request/context
     从日志推导并冻结模型历史
     流式绑定调用 -> llm/stream -> agent/assistant-stream start
       agent/assistant-stream chunk*（临时帧，process-local）
       assistant/message（成功，内嵌产生它的完整紧凑流）或 assistant/attempt（失败/重试留痕，不进模型历史）
     tool/call* -> tools/pre-execute -> tools/execute -> tools/post-execute -> tool/result*
     step/end
     工具还欠一次请求，或又有新输入 -> 领取 -> 下一个 step
  -> agent/turn-stopping（serial，无 next）
turn/end
```

**三个必须记住的约束**：

1. `turn/*`、`step/*`、`system/message`、`user/message`、`assistant/message`、`assistant/attempt`、`tool/*` 是**持久会话事件**；其余是**活体扩展点**。
2. `agent/pre-step`、`agent/request`、`llm/stream`、`tools/*` 是 **waterfall，监听器必须调 `next()`**；`agent/turn-stopping` 是 **serial**，没有 `next()`。
3. **模型可见 ⟺ 已记录**。任何新的模型可见输入，都必须新增一个会话事件。

### 5.4 工具执行管线（第二遍读代码时的重点）

| 步骤 | 事件 / 机制 | 谁用 |
|---|---|---|
| 记录调用 | `tool/call` session 事件 | 日志（先落盘再执行） |
| 前置策略 | `tools/pre-execute` waterfall | hook、权限、沙箱 |
| 单调守卫 | 注册的 guard（只能 deny，后续监听器无法撤销） | 最终否决 |
| 人工审批 | `ctx.approval` 一次性询问，无人可答即拒绝 | 危险操作 |
| 环绕执行 | `tools/execute` waterfall | 超时、重试、指标 |
| 工具本体 | `execute()` | 业务实现 |
| 写入意图 | `fs/write-intent` / `fs/edit-intent`（仅文件变更类工具） | 文件守卫 |
| 内容投影 | `ToolDefinition.projectContent` | 执行侧准备好的文本/图片 |
| 后置策略 | `tools/post-execute` waterfall | accept / block / replace / 追加上下文 |
| 最终内容 | `ToolDefinition.finalizeContent` | 内容层最后一道不变量 |
| 最终通知 | `tools/result`（同步、只读冻结结果） | 观测 |
| 记录结果 | `tool/result` session 事件 | 日志 |

完整的流程图见 [docs/tool-execution-pipeline.md](docs/tool-execution-pipeline.md)，那张 mermaid 值得打印出来贴在显示器旁边。

### 5.5 动手实验（这一步决定你是"读懂了"还是"以为读懂了"）

1. **接 mock 模型跑通一轮**：`pnpm run mock:llm` 起一个可编程的 Messages 兼容服务，把适配器 `baseURL` 指过去。这样你不用花 token 就能反复观察失败分支（`partial_disconnect`、`rate_limit`、`tool_call_success`、`slow_success` 等）。
2. **打印事件序列**：在 `Session` 的 append 路径打一行日志，跑一轮最简单的对话，把事件序列抄下来，对照 5.3 的伪代码。
3. **打断一次**：带一个自定义工具让它调用，中途 Ctrl+C，重启后 resume 同一会话，观察 `turn/end` 是如何被补齐的（`repair.ts`）。
4. **看一次失败重试**：让 mock server 先吐 `rate_limit` 再成功，观察 `assistant/attempt` 事件与 `llm-retry` 插件。
5. **加一个工具**：照 [docs/cookbook/adding-a-tool.md](docs/cookbook/adding-a-tool.md) 写一个，然后确认它的 schema 自动出现在系统提示词里（`--dump-config` 看不到，要看实际请求）。

### 5.6 自测问题

- `agent/pre-step` 返回 reject 时，为什么必须"开一个空的持久 turn"而不是干脆什么都不写？
- `assistant/message` 和 `assistant/attempt` 的区别是什么？为什么失败的尝试也要落盘？
- 为什么工具调用必须先记 `tool/call` 再执行，而不是执行完一起记？
- `tools/pre-execute` 和 guard 有什么区别？为什么 guard 必须单调（只能 deny 不能推翻）？
- `deriveMessages()` 为什么是纯函数？如果它依赖运行时状态会出什么问题？
- 请求是"不可变且冻结"的，好处是什么？代价是什么？

---

<a id="6-阶段-3能力-seam2-周"></a>
## 6. 阶段 3：能力 seam（2 周）

### 6.1 什么叫 seam（这是本项目的核心抽象，务必理解透）

一个 **能力 seam** = 三个角色同时存在：

1. **Service Definition**：占住 `ctx.<key>` 的那个 `Service`（抽象类如 `ShellExecutor`，或具体注册表如 `WebRuntime`）。**永远不是 TypeScript `interface`。**
2. **Service Provider**：一个或多个实现。
3. **Consumer**：注入该服务的使用方，通常是面向模型的工具。

> 只有"定义"没有"provider + consumer"不叫 seam。加一个能力 = 三个角色一起设计。

seam 的价值：**换一个 provider 就换了整个产品行为**，无需 fork。比如文件系统和子进程共享同一个"执行世界"，把两者指向远程沙箱，Bash、PTY、LSP 会一起搬过去。

### 6.2 优先吃透的 seam（按重要性排序）

| 优先级 | seam | Definition 包 | Provider 示例 | Consumer 示例 | 文档 |
|---|---|---|---|---|---|
| ★★★ | 文件系统 | `packages/fs/fs` | `fs-local`、`fs-sandbox` | `tool-fs`、`tool-fs-search`、`tool-str-replace-editor` | [docs/subsystems/filesystem.md](docs/subsystems/filesystem.md) |
| ★★★ | 子进程 | `packages/subprocess/subprocess` | `subprocess-local`、`win32-process` | shell 后端 | [docs/subsystems/subprocess.md](docs/subsystems/subprocess.md) |
| ★★★ | Shell 执行 | `packages/shell/shell` | `bash-local`、`bash-sandbox`、`pwsh-local`、`pwsh-sandbox` | `tool-bash`、`tool-pwsh` | [docs/subsystems/shell.md](docs/subsystems/shell.md) |
| ★★★ | 进程隔离 | `packages/sandbox/sandbox` | `sandbox-local`、`sandbox-windows-acl`（+ bwrap / Landlock / Seatbelt 后端） | 所有 spawn 的消费者 | [docs/subsystems/sandbox.md](docs/subsystems/sandbox.md) |
| ★★☆ | LLM | `packages/llm/llm` | `llm-deepseek`、`llm-pi-ai` | agent-loop | [docs/subsystems/llm-streaming.md](docs/subsystems/llm-streaming.md) |
| ★★☆ | 工具注册表 | `packages/core/tools` | `tool-registry-native`、`tool-registry-ptc` | agent-loop | [docs/subsystems/tools.md](docs/subsystems/tools.md) |
| ★★☆ | 子 Agent | `packages/subagent/subagent` | `subagent-fork-in-process`、`subagent-spawn-in-process`、`subagent-dsh-sdk` | `tool-subagent` | [docs/subsystems/subagent.md](docs/subsystems/subagent.md) |
| ★★☆ | 技能 | `packages/skill/skill` | `skill-filesystem`、`skill-office` | `tool-skill` | [docs/subsystems/skills.md](docs/subsystems/skills.md) |
| ★★☆ | 持久化 | `packages/session/session-persistence` | `session-persistence-jsonl`、`session-persistence-sqlite` | `session-data-persisted` | [docs/subsystems/persistence.md](docs/subsystems/persistence.md) |
| ★☆☆ | Web 搜索/抓取 | `packages/web/web` | `web-search-deepseek`、`web-fetch-http` | `tool-web` | [docs/subsystems/web.md](docs/subsystems/web.md) |
| ★☆☆ | 上下文压缩 | `packages/compaction/compaction` | `compaction-basic`、`compaction-image-offload`、`compaction-tool-result-pruner` | `command-compact` | [docs/subsystems/compaction.md](docs/subsystems/compaction.md) |
| ★☆☆ | MCP | `packages/mcp/mcp-client` | 按 server 配置实例化 | 工具直接注册到 `ctx.tools`（名字形如 `mcp__github__create_issue`） | [docs/subsystems/mcp.md](docs/subsystems/mcp.md) |
| ★☆☆ | 终端（PTY） | `packages/terminal/terminal` | `terminal-bash` | `tool-bash-persistent`、`tool-pwsh-persistent`、实验性的 `tool-terminal` | [docs/subsystems/terminal.md](docs/subsystems/terminal.md) |

### 6.3 学习顺序建议

**第一周（执行世界）**：`fs` → `subprocess` → `shell` → `sandbox`。这四个连在一起构成"Agent 能对机器做什么"，也是安全模型的核心。读完后你应该能回答："沙箱是怎么把 Bash、PTY、LSP 一起约束住的？"

**第二周（认知扩展）**：`subagent` → `skill` → `mcp` → `compaction`。这四个决定"Agent 能调用多少额外智能"。

配套阅读：[docs/capability-seams.md](docs/capability-seams.md)（能力图谱）、[docs/cookbook/extension-cookbook.md](docs/cookbook/extension-cookbook.md)（功能 → 机制对照表）。

### 6.4 动手练习

1. 照 [docs/cookbook/adding-an-llm-adapter.md](docs/cookbook/adding-an-llm-adapter.md) 手写第 n 个 LLM 适配器（先对着 `llm-deepseek` 抄结构，别一开始就创新）。
2. 给 `fs` 写一个"只读 provider"，用配置切换过去，验证 `read` 能用而 `write` 被拒。
3. 用 `ctx.tools.guard()` 加一条"禁止 `rm -rf`"的单调守卫，确认后续监听器无法推翻。
4. 给 `subagent` 换 provider，观察同一份提示词在不同 provider 下的行为差异。

### 6.5 自测问题

- 为什么 `seam` 的 Definition 必须是 `Service` 类而不是 TypeScript `interface`？
- 文件和子进程"共享执行世界"具体是什么意思？换远程沙箱时，为什么要连 LSP 一起搬？
- 沙箱是"进程隔离"还是"路径限制"？两者边界在哪？
- 子 Agent 的 `lineage`（父/子事实）为什么只作为数据传递，而不影响可见性？

---

<a id="7-阶段-4装配与启动1-周"></a>
## 7. 阶段 4：装配与启动（1 周）

### 7.1 三个概念

| 概念 | 定义 | 存放位置 |
|---|---|---|
| **profile** | 一个有名字的"组合"，列出它叠了哪些 bundle，并持有用户自己的 `cordis.patch.yml` | `$DSH_HOME/profiles/<name>/` |
| **bundle** | 一种"配置行 + 它们挂载的代码"的分发格式，插进来的东西仍然能被上层 patch | 各包的 `package.json` 里 `dsh.bundle` 指向 patch 文件 |
| **patch** | 按 `id` 定位某一行替换其整份 config，或插入新行 | `*.cordis.patch.yml` / `cordis.patch.yml` |

**层叠顺序**（后者覆盖前者）：

```text
profile 声明的有序 bundles
  -> profile 自己的 cordis.patch.yml
  -> home 级 patch
  -> 命令行 --patch 覆盖层
```

### 7.2 必读文件

| 文件 | 看点 |
|---|---|
| [packages/bundle/base/cordis.patch.yml](packages/bundle/base/cordis.patch.yml) | 共享第一层：模型适配器、工具、持久化、沙箱与审批策略、设置、凭据、遥测 |
| [packages/bundle/web-app/cordis.patch.yml](packages/bundle/web-app/cordis.patch.yml) | 在 base 之上加浏览器应用；默认端口 `3080` 在这里 |
| [packages/bundle/sdk-minimal/cordis.patch.yml](packages/bundle/sdk-minimal/cordis.patch.yml) | **唯一不套 base 的完整显式树**——学习"最小可运行组合"的最佳样本 |
| [packages/boot/app-boot/src/index.ts](packages/boot/app-boot/src/index.ts) | 真正的装配器：读 bundle patch、读 profile patch、应用到空根 |
| [packages/boot/app-boot/src/profile-context.ts](packages/boot/app-boot/src/profile-context.ts) | `readBundlePatches` / `readProfilePatches` |
| [apps/cli/src/args.ts](apps/cli/src/args.ts) | CLI 只解析自己拥有的东西（profile、patch、dump），其余原样透传给 profile |
| [apps/cli/src/bin.ts](apps/cli/src/bin.ts) | 入口 |
| [packages/boot/plugin-manager](packages/boot/plugin-manager/README.md) | 运行期装插件 |

### 7.3 命令行速查

| 命令 | 作用 |
|---|---|
| `dsh --profile web` / `dsh web` | 启动 Web profile |
| `dsh headless "任务"` | 一次性跑完打印结果 |
| `dsh --dump-config` | 打印**组合后**的完整插件树（含用户层） |
| `dsh --dump-default-config` | 打印**不含用户层和 --patch** 的树（只含 bundle 层） |
| `dsh --dump-config-schema` | 打印 profile 行与 patch 的 JSON Schema |
| `dsh --patch a.yml --patch b.yml` | 追加覆盖层（可重复） |
| `dsh plugin --profile web add <pkg>` | 往 profile 里装持久插件 |
| `dsh web --port 0 --no-open` | 随机端口、不开浏览器 |

### 7.4 动手练习

1. 跑 `dsh --profile web --dump-config > tree.yml`，然后 `--dump-default-config` 再导一份，**diff 两份文件**——被 diff 出来的就是"用户层做了什么"。
2. 在 web profile 的 `cordis.patch.yml` 里把 `llm-deepseek` 的 `baseURL` 指到 `pnpm run mock:llm` 起的服务，验证不改代码就能换模型端点。
3. 用 `--patch` 挂一个本地未发布的插件目录（参考 [packages/experimental/inspector/cordis.source.patch.yml](packages/experimental/inspector/cordis.source.patch.yml) 的写法）。
4. 故意把某一行写错，观察"配置错误在加载时立刻报错"而不是静默跳过。

### 7.5 自测问题

- 为什么 patch 是"替换整份 config"而不是"深合并"？这个选择避免了什么问题？
- 为什么"行顺序不承载加载语义"？（提示：激活由服务可用性驱动）
- `sdk-minimal` 为什么不套 `dsh-base`？它牺牲了什么、换来了什么？
- 缺配置时报错的最佳时机是什么？（答案：自包含就报在加载期，否则报在最早可解析点）

---

<a id="8-阶段-5远程与-ui15-周"></a>
## 8. 阶段 5：远程与 UI（1.5 周）

**这一阶段的目标不是精通，而是"能说出一次点击的完整路径"。**

### 8.1 阅读路线

1. [docs/subsystems/web-server.md](docs/subsystems/web-server.md) —— 路由、配置、`WebServer` 服务
2. [packages/host/webserver](packages/host/webserver/README.md) —— 默认 `127.0.0.1:3080`
3. [docs/subsystems/typert.md](docs/subsystems/typert.md) —— 远程调用描述符、Host Gateway / Client API 边界
4. [packages/api/gateway](packages/api/gateway/README.md)、[packages/api/remote-access](packages/api/remote-access/README.md) —— RPC 与按方法授权
5. [docs/subsystems/web-client.md](docs/subsystems/web-client.md) —— 分层、浏览器 boot、远程通信、客户端模型
6. [docs/subsystems/conversation.md](docs/subsystems/conversation.md) —— 会话节点装配
7. [docs/cookbook/adding-a-remote-api.md](docs/cookbook/adding-a-remote-api.md)、[docs/cookbook/adding-a-settings-card.md](docs/cookbook/adding-a-settings-card.md)

### 8.2 关键机制

| 机制 | 说明 |
|---|---|
| **Browser boot 注入** | `window.__DSH_BOOT__` 携带客户端插件清单，由 host 侧 modules 扫描生成 |
| **Client plugin** | `packages/client/*` 下的独立客户端包，按 UI 槽位注册 |
| **实时流** | `agent/assistant-stream` 是 process-local 的 start/chunk/end 帧，Web 的"会话跟随"适配器是它唯一的远程消费者 |
| **增量渲染** | 活的 UI 来自 `agent/assistant-stream`；持久内容一律从 `session/event` 派生 |
| **会话投影** | `ctx.sessionProjections` 注册折叠单元，载体通过 `snapshot()` 读客户端视图 |

**UI 开发铁律**（[docs/web-styling.md](docs/web-styling.md)）：Host 侧 presenter 必须是纯函数；Web 卡片从原始事件 + 持久化的 `result.meta` 派生。

### 8.3 动手练习

1. `pnpm run start:web`，打开 `http://127.0.0.1:3080`，用 DevTools 看 websocket 上流动的事件帧，对照 `SessionEventMap` 命名。
2. 写一个只读的客户端插件，用 `tool.call.toolview` 槽位给自己的工具渲染一张自定义卡片。
3. 加一条 RPC 方法，从 UI 按钮调到 Host 侧服务（照 `adding-a-remote-api` 走）。

### 8.4 自测问题

- 为什么 `agent/assistant-stream` 是"process-local"的，而 `assistant/message` 是持久的？两者边界在哪？
- 刷新页面后，进行中的消息为什么还能显示完整？靠的是什么？
- 客户端插件不能硬编码 UI 文案，为什么？校验脚本是哪个？

---

<a id="9-阶段-6持久化与演进1-周"></a>
## 9. 阶段 6：持久化与演进（1 周）

**这是本项目最有工程含金量的部分，也是最容易被跳过、复刻时最容易翻车的部分。**

### 9.1 核心事实

- 每个会话一个目录：`$DSH_HOME/sessions/--<规范化cwd>--/<编码id>/session.v4.jsonl.zstd`
  - `--cwd--` 是可读的"项目目录"，没有 cwd 时是 `_no-cwd/`
  - 文件名带版本号：v0 是 `session.jsonl[.zstd]`，v1 及以后是 `session.vN.jsonl[.zstd]`
  - 压缩可关：`compression: 'zstd' | 'none'`
- **模型历史从日志推导**：`deriveMessages()` 是纯函数；`assistant/message` 内嵌产生它的完整紧凑流。
- **提交过的代际永远不改名、不覆盖、不删除**。迁移是"在旁边发布一个新的 vN+1 文件"，旧文件原样保留。
- **相邻迁移链**：`session-format-v0-to-v1` → `v1-to-v2` → `v2-to-v3` → `v3-to-v4`，每个包只负责一步。
- **崩溃恢复**：只修"未封口的尾部段落"；已发布的格式只允许为"已被后续 `turn/start` 封存"的特定中断补一个缺失的 `turn/end`。

### 9.2 必读

| 文件 | 看点 |
|---|---|
| [docs/subsystems/persistence.md](docs/subsystems/persistence.md) | `SessionPersistence` seam、JSONL provider、`session/flush`、崩溃恢复、`SessionHeader` |
| [docs/persistence-catalog.md](docs/persistence-catalog.md) | 持久化面全量目录（生成） |
| [docs/session-format-status.md](docs/session-format-status.md) | 版本/状态权威说明 |
| [docs/cookbook/adding-a-session-format-version.md](docs/cookbook/adding-a-session-format-version.md) | 加一个格式版本的正确做法 |
| [docs/cookbook/reviewing-persistence-type-changes.md](docs/cookbook/reviewing-persistence-type-changes.md) | 改持久化类型时必须确认什么 |
| [packages/core/session/src/repair.ts](packages/core/session/src/repair.ts) | 尾部修复实现 |

### 9.3 动手练习（强烈建议做，这是"吃透"的分水岭）

1. 用 Node 写个 20 行脚本，读 `~/.dsh/sessions/**/session.v4.jsonl.zstd`（用 `zstd` 解压），逐行 JSON 解析，打印事件类型序列。
2. 把这个事件序列喂给一个自己实现的 `fold(events) -> Message[]`，还原出对话历史，和 UI 上显示的内容逐条比对。
3. 故意截断文件尾部制造"未封口 turn"，再启动 dsh，观察修复逻辑补了什么。
4. 用 `--resume` 恢复，再 `fork` 一次，对比父子会话的前缀事件是否一致。

### 9.4 自测问题

- 为什么"模型可见 ⟺ 已记录"是硬约束，而不是工程偏好？
- 为什么迁移必须"发布新代际"而不是"原地升级"？
- `assistant/attempt` 为什么"保留失败的尝试但不加入模型历史"？
- 如果 UI 的增量来自 `agent/assistant-stream`，而进程硬崩了，什么会丢？为什么这个丢失是可接受的？

---

<a id="10-阶段-7复刻计划毕业设计4-8-周"></a>
## 10. 阶段 7：复刻计划（毕业设计，4-8 周）

> **最重要的建议：不要复刻 435 个包。** 复刻"架构模式"，不是复刻"产品表面积"。用你自己的语言/技术栈写，但**保持同样的分层与服务边界**——这样你才是真的理解了这套逻辑。

### 10.1 复刻范围界定

| 类别 | 要不要复刻 | 理由 |
|---|---|---|
| Cordis（插件/服务/事件/effect） | **要**（可以简化，但四要素不能少） | 整个架构的地基 |
| session 日志 + `deriveMessages` | **要** | 一切可恢复性的来源 |
| agent-loop（turn/step/waterfall 扩展点） | **要** | 产品核心 |
| LLM 适配器 seam + StreamChunk | **要** | 可替换性的最小证明 |
| tools 注册表 + 执行管线 | **要** | 扩展点设计的样板 |
| system-prompt 分段装配 | **要** | 决定模型行为的组装方式 |
| 持久化（JSONL + 修复 + 迁移） | **要**（先不做迁移，只做修复） | 复刻里最容易漏、最值钱 |
| 1–2 个能力 seam（如 fs / subagent） | **要**（证明 seam 模式可推广） | 验证抽象是否成立 |
| profile / bundle / patch 装配 | **要**（简化成 2 层即可） | 决定"能不能不改代码换行为" |
| 39 个内置工具 | 只做 3–5 个 | 工具是填充物，不是架构 |
| Web/Desktop/Python SDK/ACP 四套外壳 | 只做 1 套（命令行最简单） | 外壳是产品化成本 |
| 双语文档流水线、CI 门禁、桌面签名打包、原生 addon | **不要** | 与核心逻辑无关 |

### 10.2 里程碑

#### M0：最小闭环（约 1 周）

**目标**：`node demo.mjs "你好"` 能跑通一轮完整的 turn，事件序列打印正确。

| 要实现 | 验收标准 |
|---|---|
| 极简 Context：`service()`、`effect()`、`on()`、`emit()`、`waterfall()`、`inject` | 能加载一个插件并正确卸载回滚 |
| Session：append-only 事件数组 + `deriveMessages()` | 传入事件数组能还原出 `Message[]` |
| Agent Loop：`kick → turn → step` 骨架 | 打印 `turn/start, step/start, request/header, user/message, assistant/message, step/end, turn/end` |
| Mock 适配器：返回固定 `StreamChunk` 序列 | 不改代码即可换成真实 API |

> 关键点：**先把事件设计对，再写逻辑**。M0 的成败在于你的 `SessionEventMap` 是否和 dsh 一样"每个模型可见事实都有一个事件"。

#### M1：流式与工具（1–2 周）

| 要实现 | 验收标准 |
|---|---|
| SSE 流式解析 + 块装配（对应 `BlockAssembler`） | 能看到逐字输出的临时帧，结束后只落一条 `assistant/message` |
| 工具注册表 + `ToolDefinition`（name/description/schema/execute/common 输出投影） | 注册的工具自动进入请求的 tools 列表 |
| 工具调用管线：`pre-execute → execute → post-execute → result` 四个扩展点 | 写一个"禁止某工具"的监听器，能拦住调用且模型收到明确的拒绝结果 |
| 工具结果回填 + 下一 step | 模型能基于工具结果继续回答 |
| 失败与重试：`assistant/attempt` | 模拟 429，看到重试且失败的尝试留痕 |

#### M2：持久化与恢复（1 周）

| 要实现 | 验收标准 |
|---|---|
| JSONL 落盘（一事件一行）+ 会话目录约定 | 重启进程后能读回 |
| `resume` 恢复 | `resume <id>` 接上之前的上下文继续 |
| 尾部修复 | 强杀进程后启动，自动补齐未闭合 turn |
| `fork`（前缀继承） | 分叉出的子会话前缀与父一致 |

#### M3：作用域与委派（1–2 周）

| 要实现 | 验收标准 |
|---|---|
| 作用域化注册：全局 vs 单 agent，同名 shadowing | 两个 agent 能看到不同的工具集 |
| 限制（restriction）：被过滤掉的工具既不在提示词里、也无法执行 | 用不存在的工具名去调用，报错无法区分 |
| `subagent` seam + 一个 fork-in-process provider | 主 agent 能派生子 agent 并拿回结果 |
| lineage 作为数据（不影响可见性） | 子 agent 看不到父的私有工具，但能记录父子关系 |

#### M4：产品化装配（1 周）

| 要实现 | 验收标准 |
|---|---|
| profile + bundle + patch 两层叠加 | 不改代码，仅靠 YAML 换掉 LLM provider |
| `--dump-config` 等价能力 | 打印组合后的完整插件树 |
| headless profile：一次任务、打印结果、退出 | `myagent headless "..."` 可跑 |
| 配置校验：错配置加载期就报错 | 故意写错字段，加载即失败且信息可定位 |

#### M5（选做）：Web 与远程（2 周）

| 要实现 | 验收标准 |
|---|---|
| RPC 层（等价 Typert Gateway）+ 方法级授权 | UI 能列出会话、打开会话 |
| 事件流推送 | 浏览器里能看到流式输出 |
| 客户端插件骨架 + 一个自定义卡片 | 自定义工具在 UI 上有独立渲染 |

#### M6（选做）：高级特性

按兴趣挑：上下文压缩、PTC（把工具暴露成可编程函数）、workflow、MCP 接入、沙箱、LSP。

### 10.3 复刻时的自查清单

- [ ] 我的每个"能力"都能被替换成另一个实现吗？
- [ ] 我的每个注册都能被撤销、且撤销后不残留吗？
- [ ] 我的主循环里，有没有为了某个具体功能而加的特判？（有就说明抽象漏了）
- [ ] 我的每个模型可见输入，重启后能重建吗？
- [ ] 我的扩展点是不是 waterfall 且能被正确委托？
- [ ] 我有没有把"策略"写进"机制"里？（策略应该挂在扩展点上，不是写进循环）

---

<a id="11-阅读技巧与调试手段"></a>
## 11. 阅读技巧与调试手段

### 11.1 七条高效阅读法

1. **中英对照读**。`foo.md` 和 `foo.zh.md` 逐节对应，先读中文建立直觉，卡住时读英文校准术语（中文翻译有时会比原文更"顺"但更含糊）。
2. **先看生成目录，再看源码**。`docs/tool-catalog.md`、`docs/config-catalog.md`、`docs/module-graph.md`、`docs/persistence-catalog.md` 都是从源码生成的**权威索引**，用它们反查比全库 grep 快 10 倍。
3. **用 `--dump-config` 代替猜**。想知道"实际跑起来是什么组合"，永远导出来看，不要从源码推。
4. **读 README 的固定骨架**。每个包的 README 结构一致：`Summary → Use this package → Understand the implementation → Further Exploration → Model Experience → Known Limitations → Dev Note`。**"Model Experience" 一节尤其值得读**，它描述模型实际看到什么。
5. **`docs/subsystems/` 的 `Cordis API` 区是生成的**，里面是服务方法与事件的权威签名。查 API 只看这里，别看源码猜。
6. **把 `.agents/notes/` 当"设计评审记录"读**。想知道"为什么这么设计"，答案几乎都在 `implemented/architecture/` 或 `implemented/process/` 下。注意 `archived/` 是冻结历史，不能当现状。
7. **用测试当行为规范**。`snapshots/session/`（241 个用例）和 `snapshots/web/`（85 个用例）本质上是"可执行的产品说明书"。想看某功能实际行为，直接读对应快照。

### 11.2 调试手段速查

| 想做的事 | 手段 |
|---|---|
| 不花 token 跑真实链路 | `pnpm run mock:llm`，把 `baseURL` 指过去 |
| 复现失败分支 | mock server 的脚本化行为：`partial_disconnect` / `rate_limit` / `tool_call_success` / `slow_success` / `malformed` |
| 回放历史请求 | `packages/test-support/llm-replay` |
| 观察 agent 内部 | `pnpm run demo:inspector`（带 inspector 插件起 Web） |
| 验证行为没变 | `pnpm run test:snapshot`（无需 key） |
| 看真实请求长什么样 | `snapshots/**/system-prompt.expected.md` 就是请求的系统提示词快照 |
| 找"谁消费了这个事件" | [docs/event-producer-consumer.md](docs/event-producer-consumer.md) |

### 11.3 一个"元技巧"：用 dsh 自己学 dsh

这个仓库本身就是一个 agent 产品。装好之后你可以让 dsh 去读它自己的代码：

```sh
pnpm run dsh --profile headless "读 docs/architecture.md，用中文给我讲清楚 turn flow 里每一步对应哪个包的什么函数"
```

或者用 `subagent`/`workflow` 工具并行读多个子系统文档。**这是这个仓库最独特的优势，用足它。**

---

<a id="12-避坑清单"></a>
## 12. 避坑清单

| # | 坑 | 正确姿势 |
|---|---|---|
| 1 | Node 版本不对（本机 v22，要求 24）就急着 `pnpm install` | 先升级 Node，再装依赖 |
| 2 | 想从 `packages/` 第一个目录线性读到第 56 个 | 按链路读：session → llm → tools → agent → agent-loop |
| 3 | 跳过 Cordis 直接看 agent-loop | 一定先过 primer + 教程 1–7 |
| 4 | 把 `docs/architecture.md` 只读一遍 | 至少三遍：阶段 2 前、阶段 2 后、阶段 4 后 |
| 5 | 以为改动主循环是正常扩展方式 | 新行为挂到扩展点上；改 `agent-loop` 必须同步更新架构文档 |
| 6 | waterfall 监听器忘了调 `next()` | 不委托就会短路整条链，这是最常见的隐性 bug |
| 7 | 加了一行模型可见的逻辑却没加会话事件 | 违反"模型可见 ⟺ 已记录"，重启后行为不一致 |
| 8 | 把持久化留到最后做 | 复刻时把它放在 M2，越晚越痛 |
| 9 | 一上来就复刻 Web/Desktop | 先做 CLI，外壳永远最后 |
| 10 | 把配置硬编码进插件 | 部署相关选择必须是可校验的 `Config` 字段 |
| 11 | 用 `--dump-config` 的输出当"源码结构" | 它是**组合结果**，不是源码目录树 |
| 12 | 把 `archived/` 里的 Agent Note 当现状权威 | 冻结历史，只描述当时决策 |
| 13 | 盲目跑全量测试 | 先跑相关包的定向测试 + `test:snapshot`，全量交给 CI |

---

<a id="13-附录"></a>
## 13. 附录

### 13.1 仓库目录地图

```text
D:\StoreDevelopmentSoft\gitcode\deepseek-harness\
├─ vendor/            内置的 Cordis 框架源码（已 rescope 到 @deepseek-ai/）
├─ packages/          56 个分组 / 435 个包
│   ├─ core/          产品主干：session, system-prompt, tools, agent, agent-loop, scope
│   ├─ llm/           LLM seam + 各家适配器
│   ├─ session/       持久化、格式版本与迁移、投影、查询
│   ├─ fs/ shell/ subprocess/ sandbox/ terminal/   ← 执行世界
│   ├─ subagent/ skill/ mcp/ web/                  ← 认知扩展
│   ├─ boot/          profile / bundle / patch 装配、plugin-manager、HMR
│   ├─ api/ host/ client/                          ← 远程与 UI
│   ├─ bundle/        base / web-app / headless / sdk-app / sdk-minimal / acp-app
│   ├─ preset/ settings/ credentials/ goal/ schedule/ todo/ plan/ deliverables/ …
│   ├─ test-support/  mock server、replay、testkit（学习时的大杀器）
│   └─ experimental/  评估中的能力（status 与稳定包不同）
├─ apps/              cli / web / desktop / desktop-host / …
├─ python/            Python SDK 与运行时（打包真实 dsh 可执行文件）
├─ native/            Landlock launcher、flock 绑定等原生模块
├─ docs/              24 篇顶层设计文档 + 74 篇子系统参考 + 14 篇 cookbook + i18n 规则
├─ snapshots/         会话/Web/SDK/ACP 的行为快照（可执行的产品说明书）
├─ .agents/           Agent 工作流：notes（设计决策记录） + skills（可复用工作流）
├─ scripts/           各类校验门禁与代码生成器
└─ website/           VitePress 文档站
```

### 13.2 术语表（摘自 [docs/glossary.md](docs/glossary.md)）

| 术语 | 含义 |
|---|---|
| **seam** | 可替换能力 = Service Definition + Provider + Consumer，三者齐全才算 |
| **scope** | 注册的作用域单位；一个活 agent 就是自己作用域的 key |
| **shadowing** | 最具体者胜的同名解析：作用域内注册会覆盖同名全局注册 |
| **restriction** | 过滤某个 scope 继承来的工具，被过滤者既不在提示词里也无法执行 |
| **setup window** | 创建 agent 的时机窗口：此时可注册，但绝不能驱动 agent |
| **lineage** | 父子事实（数据），永不影响可见性 |
| **turn / step** | step = 一次模型请求 + 它调用的工具；turn = 零个或多个 step |
| **模型可见 ⟺ 已记录** | 任何进入模型请求的内容都必须能从会话日志重建 |

### 13.3 必读文档索引（按重要性）

| 优先级 | 文档 |
|---|---|
| P0 | [docs/architecture.md](docs/architecture.md) |
| P0 | [docs/cordis-primer.md](docs/cordis-primer.md) + [docs/cordis-tutorial/index.md](docs/cordis-tutorial/index.md) |
| P0 | [docs/agent-lifecycle.md](docs/agent-lifecycle.md) |
| P0 | [docs/subsystems/core.md](docs/subsystems/core.md)、[docs/subsystems/session.md](docs/subsystems/session.md)、[docs/subsystems/tools.md](docs/subsystems/tools.md)、[docs/subsystems/llm-streaming.md](docs/subsystems/llm-streaming.md) |
| P1 | [docs/tool-execution-pipeline.md](docs/tool-execution-pipeline.md)、[docs/capability-seams.md](docs/capability-seams.md) |
| P1 | [docs/subsystems/persistence.md](docs/subsystems/persistence.md)、[docs/subsystems/system-prompt.md](docs/subsystems/system-prompt.md) |
| P1 | [packages/core/agent-loop/README.md](packages/core/agent-loop/README.md) |
| P2 | [docs/glossary.md](docs/glossary.md)、[docs/event-producer-consumer.md](docs/event-producer-consumer.md) |
| P2 | [docs/cookbook/extension-cookbook.md](docs/cookbook/extension-cookbook.md) |
| P3 | [docs/development.md](docs/development.md)、[docs/testing.md](docs/testing.md) |

### 13.4 12 周计划表

| 周 | 主任务 | 周末自检 |
|---|---|---|
| 1 | 阶段 0 + 阶段 1（环境 + Cordis 1–4 章） | 能自己写一个带服务声明和事件的插件 |
| 2 | 阶段 1 收尾（5–7 章）+ 开始架构文档 | 能解释 effect 与 HMR 的关系 |
| 3 | 阶段 2：session + llm 词汇 | 能背出 `SessionEventMap` 的三大类事件 |
| 4 | 阶段 2：agent-loop 主流程 | 白纸画出 turn/step 全流程 |
| 5 | 阶段 2：tools 管线 + system-prompt | 能说出四个工具扩展点各自能做什么 |
| 6 | 阶段 2 收尾 + 实验（mock、resume、打断） | 完成 5.5 的五个实验 |
| 7 | 阶段 3：fs / subprocess / shell / sandbox | 能解释沙箱如何统一约束执行 |
| 8 | 阶段 3：subagent / skill / mcp / compaction | 能自己设计一个新 seam 的三角色 |
| 9 | 阶段 4：profile / bundle / patch / CLI | 不改代码换掉模型端点 |
| 10 | 阶段 5：typert / gateway / client | 说清一次点击的完整路径 |
| 11 | 阶段 6：日志格式 / 修复 / 迁移 | 手写脚本还原历史对话 |
| 12 | 阶段 7 启动：画自己的架构图 + 定 M0 范围 | 输出自己的会话事件设计表 |

第 13 周起进入复刻，按 M0 → M4 推进。

---

## 结语

这个项目真正的难点从来不是"代码多"，而是**抽象层数多**：Cordis 的插件模型 → Harness 的服务 seam → 主循环的事件域 → profile/bundle/patch 的装配层叠。

一旦你在脑子里把这四层叠顺了，435 个包会突然变成"同一套模式的 435 个实例"，那时候你写自己的实现，只是在重复同一个模式而已。

**建议的第一天就做一件事**：把这份文档的目录抄一遍，然后打开 [docs/architecture.md](docs/architecture.md)，从头读到尾，不查任何别的资料。读不懂的地方标记出来——那些标记，就是你接下来 12 周的地图。
