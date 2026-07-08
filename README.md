# Cursor 超详细使用指南

> **基于 Cursor 官方文档（2026年7月最新版）全面解析所有功能模块**
>
> 研究日期：2026-07-08 | 数据来源：Cursor 官方文档（cursor.com/cn/docs）及 30+ 社区技术来源交叉验证

---
>以下是正文

## 目录

1. [执行摘要](#1-执行摘要)
2. [一、开始使用](#2一开始使用)
3. [二、Agent 智能体系统（核心）](#3二agent-智能体系统核心)
4. [三、自定义系统：插件、规则、技能、MCP](#4三自定义系统插件规则技能mcp)
5. [四、Agent 运行时与部署](#5四agent-运行时与部署)
6. [五、集成系统](#6五集成系统)
7. [六、SDK 开发工具包](#7六sdk-开发工具包)
8. [七、命令行界面 CLI](#8七命令行界面-cli)
9. [九、团队与企业版](#9九团队与企业版)
10. [模型参考](#10模型参考)
11. [最佳实践与建议](#11最佳实践与建议)
12. [附录：快捷键速查表](#12附录快捷键速查表)

---

## 1. 执行摘要

**Cursor** 是一款 AI 原生代码编辑器（AI-Native IDE），由 Anysphere 公司开发，基于 VS Code 深度构建。它将 AI 作为一等公民深度集成到编辑器的每一个层面——从自动补全、代码理解、多文件编辑到终端操作，全部可通过 AI 增强。2026 年 6 月，Cursor 在首届 Compile 26 开发者活动上发布了包括全自主训练大模型、Git 平台 Origin 等重磅更新，标志着从"AI 编程编辑器"向"Agent 控制台"的战略转型。

本指南按照 Cursor 官方文档侧边栏的 **8 大功能模块**，逐一进行超详细的功能介绍和实操说明：

| 模块 | 核心价值 | 适合人群 |
|------|---------|---------|
| 开始使用 | 快速上手路径 | 新手用户 |
| Agent（智能体） | AI 自主编码核心能力 | 所有开发者 |
| 自定义 | 规则/技能/MCP/插件定制 | 中高级用户 |
| Agent 运行时 | 本地/云端/自托管部署 | DevOps/架构师 |
| 集成 | 第三方工具连接 | 团队协作者 |
| SDK | 编程式调用 Agent | 平台开发者 |
| CLI | 终端/CI/CD 集成 | 自动化工程师 |
| 团队企业版 | 组织级管理 | 技术管理者 |

---

## 二、开始使用

### 2.1 欢迎（Welcome）

Cursor 的欢迎页面是所有新用户的起点。首次启动 Cursor 时，系统会引导完成以下初始化流程：

1. **账户注册/登录** — 支持 Google 账号、GitHub 账号或邮箱注册
2. **键盘快捷键方案选择** — 可选择 VS Code 风格（推荐，降低迁移成本）或自定义方案
3. **主题选择** — 支持深色（Dark）、浅色（Light）、高对比度（High Contrast）及系统跟随模式
4. **终端环境配置** — Shell 类型（bash/zsh/fish/powershell）、字体等
5. **VS Code 设置导入（可选）** — 一键迁移原有扩展、主题、快捷键配置
6. **隐私设置选择** — 是否允许上传代码数据用于改进 AI 模型

> 💡 **提示**：随时可通过 `Ctrl+Shift+P` → 输入 `Cursor: Start Onboarding` 重新运行引导流程。

### 2.2 快速入门（Quickstart）

快速入门指南覆盖从安装到第一次有实际作用的修改的完整流程：

#### 安装步骤

| 操作系统 | 安装方式 |
|----------|----------|
| **Windows** | 下载 `.exe` 安装包，双击运行安装向导，建议勾选"添加到 PATH" |
| **macOS** | 下载 `.dmg` 文件，将 Cursor 图标拖入 Applications 文件夹 |
| **Linux (Debian/Ubuntu)** | `sudo dpkg -i cursor_*.deb` && `sudo apt-get install -f` |
| **Linux (Fedora/RHEL)** | `sudo rpm -i cursor_*.rpm` |
| **Linux (AppImage)** | 下载 AppImage，`chmod +x` 后直接运行 |

#### 第一次 AI 操作

1. 打开一个项目文件夹（File → Open Folder）
2. 按 **`Ctrl+I`**（Mac: `⌘I`）打开 Agent 聊天面板
3. 输入自然语言请求，例如："帮我创建一个 Hello World 程序"
4. 按 Enter，Agent 会分析代码库并生成代码
5. 审查生成的代码，接受或修改

### 2.3 模型与定价（Models & Pricing）

Cursor 支持多家顶级 AI 提供商的模型，以下是当前可用模型一览（截至 2026 年 7 月）：

| 模型名称 | 提供商 | 默认上下文 | 最大上下文 | 能力标签 |
|----------|--------|-----------|-----------|----------|
| **Claude Opus 4.8** | Anthropic | 300k | 1M | 🤖 Agent · 🧠 Thinking · 🖼️ Image |
| **Claude Sonnet 5** | Anthropic | 200k | 1M | 🤖 Agent · 🧠 Thinking · 🖼️ Image |
| **Claude Fable 5** | Anthropic | 300k | 1M | 🤖 Agent · 🧠 Thinking · 🖼️ Image |
| **GPT-5.5** | OpenAI | 272k | 1M | 🤖 Agent · 🧠 Thinking · 🖼️ Image |
| **GPT-5.3 Codex** | OpenAI | 272k | - | 🤖 Agent · 🧠 Thinking · 🖼️ Image |
| **Gemini 3.1 Pro** | Google | 200k | 1M | 🤖 Agent · 🧠 Thinking · 🖼️ Image |
| **Gemini 3.5 Flash** | Google | 200k | 1M | 🤖 Agent · 🧠 Thinking · 🖼️ Image |
| **Composer 2.5** | Cursor (自研) | 200k | - | 🤖 Agent · 🧠 Thinking · 🖼️ Image |
| **Grok Build 0.1** | SpaceX AI | 256k | - | 🤖 Agent · 🧠 Thinking · 🖼️ Image |

**能力说明**：
- **🤖 Agent**：可使用工具（Tool Use），能自主调用搜索、终端、文件编辑等能力
- **🧠 Thinking**：使用推理令牌（Reasoning Tokens），在回答前进行深度思考
- **🖼️ Image**：支持图片输入，可接收截图、设计稿等视觉信息

**定价要点**：
- 免费版：有限的基础模型使用额度
- Pro 版（$20/月）：完整模型访问权限，更高用量上限
- Business/Enterprise 版：按需定制，支持 SSO、审计日志等企业功能

### 2.4 更新日志（Changelog）

Cursor 保持高频更新节奏，通过官方 Changelog 页面（cursor.com/changelog）及时发布：
- 新功能上线通知
- 性能优化详情
- Bug 修复列表
- 模型升级公告

---

## 三、Agent 智能体系统（核心）

Agent 是 Cursor 最核心的功能模块——它是一个能够**独立完成复杂编码任务、运行终端命令并编辑代码**的 AI 助手。

### 3.1 概览（Overview）

#### 什么是 Agent？

Agent = **Instructions（指令）** + **Tools（工具）** + **Model（模型）**

这三个组件共同构成了 Cursor 的智能体能力：

```
┌─────────────────────────────────────┐
│            Agent 架构               │
├─────────────────────────────────────┤
│  Instructions (系统提示词 + Rules)   │ ← 引导行为
│  Tools (文件编辑/搜索/终端/网络)     │ ← 执行能力
│  Model (Claude/GPT/Gemini/...)      │ ← 推理引擎
└─────────────────────────────────────┘
```

- **Instructions**：引导智能体行为的 system prompt 和 rules
- **Tools**：文件编辑、代码库搜索（Instant Grep + 语义搜索）、终端执行、Web 搜索等
- **Model**：为该任务选择的 AI 模型

Cursor 会为每个支持的模型专门编排这些组件并调整指令和工具。

#### Agent 能做什么？

| 能力类别 | 具体功能 |
|----------|----------|
| **代码构建** | 从头构建功能、重构现有代码、编写测试 |
| **缺陷修复** | 复现问题、定位根本原因、验证修复效果 |
| **代码理解** | 理清仓库结构、解释代码逻辑、找到切入点 |
| **Git 操作** | 生成提交信息、创建 PR、代码审查 |
| **多文件编辑** | 同时编辑多个相关文件、保持一致性 |
| **终端命令** | 运行 build/test/lint 等命令并自行修复错误 |

### 3.2 Agents 窗口（Agents Window）

**Agents Window** 是 Cursor 3.0 引入的统一智能体工作区，是管理所有 Agent 任务的核心界面。

#### 核心特性

1. **并行运行多个 Agents**
   - 支持本地 Git Worktree 环境
   - 支持云端 Cloud Agents
   - 支持远程 SSH 连接
   - 所有 Agent 统一在侧边栏显示和管理

2. **多仓库布局（Multi-repo Layout）**
   - 一处管理多个项目代码库
   - 跨仓库的 Agent 协作

3. **多端入口无缝衔接**
   - 从手机、网页、Slack、GitHub、Linear 等启动的会话
   - 回到桌面端 Cursor 后可直接接管进度

4. **本地与云端无缝交接**
   - 云端 → 本地：快速迭代和测试
   - 本地 → 云端：让 Agent 在你下线后继续工作
   - 云端 Agent 会自动生成演示、截图和验证结果

5. **全新 Diffs 视图**
   - 更快的变更审查体验
   - 直接在 Agents Window 内完成 Stage、Commit、管理 PR

6. **Design Mode（浏览器标注）**
   - Agents Window 专属功能
   - 在浏览器中直接标注和指向 UI 元素

7. **Tabbed Agent Chats**
   - 更方便地管理多个对话标签页

#### 如何打开

- 快捷键：`Ctrl+Shift+P` → 输入 "Agents Window"
- 或点击设置面板中的切换选项

### 3.3 智能体评审（Agent Review）

Cursor Review 是 AI 驱动的代码审查系统，可在以下场景中使用：

- **PR 收件箱**：自动审查新提交的 Pull Request
- **PR 页面**：在 GitHub/GitLab PR 页面直接审查
- **合并队列**：审查待合并的代码变更

**Bugbot** 是 Review 系统的一个特殊模式——Agent 可以自主审查 Pull Request，无需人工触发。

### 3.4 规划（Planning）

Plan 模式是 Cursor 用于**大型任务规划**的核心功能。

#### 工作原理

1. 向 Plan 模式提交需求描述
2. Agent 会先向你提出**澄清问题**（如："通知偏好应该存储在哪里？数据库还是 localStorage？"）
3. 你回答后，Agent 生成**结构化的分步计划**
4. 计划包含可审查和验证的里程碑
5. 计划**完全可编辑**——你可以直接修改任何部分
6. 确认后 Agent 按计划逐步执行

#### 使用场景

- 大型功能开发前的架构设计
- 重构方案的制定
- 多人协作时的任务拆分

#### 最佳实践

- 把工作拆分为 Agent 能**自行校验**的步骤
- 为每个重要功能先制定计划
- 设置合适的护栏（Guardrails），让 Agent 自己发现并修复错误

### 3.5 提示工程（Prompt Engineering）

有效的提示词是发挥 Agent 能力的关键。

#### 提示词公式

```
技术栈 + 行为要求 + 限制条件 = 高质量提示词
```

#### 示例对比

| ❌ 模糊提示 | ✅ 精确提示 |
|------------|------------|
| 写一个登录功能 | 使用 React+TypeScript 实现 OAuth2.0 登录组件，不依赖第三方库，按钮需支持暗黑模式 |
| 帮我优化代码 | 对 src/utils/api.ts 进行性能优化，重点减少不必要的 re-render，保持现有 API 不变 |

#### 关键原则

1. **尽量具体**：指明技术栈、行为逻辑与限制条件
2. **逐个文件处理**：一次处理一个文件 → 生成 → 测试 → 评审
3. **先写测试再写代码**：TDD 方式给 AI 套上"紧箍咒"
4. **始终手动评审**：修正后告诉 AI 问题所在

### 3.6 调试（Debugging）

Cursor Agent 的调试能力涵盖：

- **问题复现**：根据描述重现 bug 场景
- **根因定位**：分析代码逻辑找到问题根源
- **修复验证**：自动运行测试确认修复有效
- **错误信息反馈**：将编译/运行错误直接反馈给 AI 进行针对性修复

### 3.7 设计模式（Design Patterns）

Cursor 文档中记录了经过验证的 Agent 使用模式：

| 模式 | 说明 |
|------|------|
| **/worktree** | 基于 Git Worktree 的隔离沙盒，安全探索不同实现方案 |
| **/best-of-n** | 同时调用多个顶级模型，各自在独立 worktree 中并行编写代码，对比选出最优解 |
| **子代理协作** | 创建多个具备特定技能的 AI 智能体协同工作（如"总指挥→航班研究员+酒店研究员"模式） |
| **渐进式构建** | 先做简单版本，再迭代增强 |

### 3.8 工具安全（Tool Safety）

Cursor Agent 可以调用多种工具，工具安全机制确保：

- **高风险操作的确认门禁**（如 SQL 写入、文件删除）
- **PII/机密信息扫描**
- **操作审计追踪**
- **可控的工具权限范围**

---

## 四、自定义系统：插件、规则、技能、MCP

自定义是 Cursor 区别于普通 AI 编辑器的核心竞争力之一。它让你可以在**一个地方集中管理**所有 AI 行为定制需求。

### 4.1 概览

Cursor 的自定义体系包含五大支柱：

```
┌──────────────────────────────────────────┐
│          Cursor 自定义体系                │
├──────┬──────┬──────┬──────┬─────────────┤
│ 插件 │ 规则  │ 技能  │ 子代理│    MCP     │
│Plugin│Rules │Skills│Sub-  │ Model       │
│      │      │      │Agent │ Context     │
│      │      │      │      │ Protocol    │
└──────┴──────┴──────┴──────┴─────────────┘
         ↑          ↑      ↑        ↑
    行为约束    可复用能力  专职Agent  外部工具
```

### 4.2 插件（Plugins）

插件是 Cursor 自定义能力的容器，每个 Plugin 可以包含三类内容：

| 类型 | 说明 | 示例 |
|------|------|------|
| **Skill** | 结构化指令，告诉 Cursor 在特定场景下做什么 | "写代码时始终先写类型定义" |
| **Sub-agent** | 可自主运行的 AI Agent，负责持续性任务 | "代码审查专员" |
| **Rule** | 约束规则，限制或引导 Cursor 行为 | "禁止使用 var 关键字" |

#### 官方插件：Cursor Team Kit

Cursor 官方团队维护了一套名为 **Cursor Team Kit** 的开源插件集合，托管在 `github.com/cursor/plugins`（MIT 协议），包含 **17 个 AI 工作流**。

**安装方式极简**：在 Cursor 中输入 `/add-plugin cursor-team-kit` 即可完成安装。
- 无需配置文件
- 无第三方依赖
- 所有 Skill 均纯本地运行

### 4.3 规则（Rules）

规则为 Agent 提供**系统级持久指令**。由于大语言模型在不同补全之间不会保留记忆，规则在提示级别提供持久、可复用的上下文。

#### 四种规则类型

| 类型 | 存储位置 | 作用范围 | 管理方式 |
|------|----------|----------|----------|
| **项目规则** | `.cursor/rules/` 目录 | 当前代码库内 | 版本控制（Git） |
| **用户规则** | Cursor 设置中 | 整个 Cursor 环境 | 个人设置面板 |
| **团队规则** | Admin Dashboard | 全团队（Team/Enterprise） | 管理员控制台集中管理 |
| **AGENTS.md** | 项目根目录 | 当前代码库（简化版） | Markdown 格式，手动编辑 |

#### 规则的工作原理

当规则被应用时，其内容会被**添加到模型上下文的起始位置**，确保 AI 在生成代码、理解编辑或协助处理工作流程时获得一致的指导。

#### 实用规则示例

```markdown
# Commands
- `npm run build`: Build the project
- `npm run typecheck`: Run the typechecker
- `npm run test`: Run tests (prefer single test files for speed)

# 代码风格
- 使用 ES 模块(import/export)，而非 CommonJS(require)
- 尽可能使用解构导入: `import { foo } from 'bar'`
- 参考 `components/Button.tsx` 了解标准组件结构

# Workflow
- Always typecheck after making changes
- Write tests before implementing features
- Keep functions under 50 lines
```

#### .cursorrules 文件

`.cursorrules` 是项目根目录下的特殊文件，用于快速定义项目级别的 AI 行为规则：

- **定制 AI 行为**：根据项目特定需求调整 AI 的响应
- **保证一致性**：确保 AI 生成的代码与项目样式一致
- **提供上下文**：包含项目架构决策、常用方法、依赖关系等信息
- **团队对齐**：共享 .cursorrules 确保团队成员获得一致的 AI 辅助

> 💡 参考资源：[cursor.directory](https://cursor.directory) 提供了 30+ 主流语言/框架的 .cursorrules 模板，涵盖 Python、FastAPI、Django、Next.js、TypeScript、Node.js 等。

#### 如何生成规则

- 使用 `/generate rules` 命令自动生成
- 或手动创建 5-10 条清晰的项目约束
- 建议：将设计文档放在 `cursor/` 目录帮助 AI 理解全局架构

### 4.4 技能（Skills）

技能是**可复用的 AI 能力模块**，是一段结构化的指令，定义了 Cursor 在特定场景下应该如何行动。

#### 技能与规则的区别

| 维度 | 规则 (Rules) | 技能 (Skills) |
|------|-------------|---------------|
| **性质** | 约束性/持久性 | 能力性/场景化 |
| **触发方式** | 每次对话自动注入 | 按需调用（如 `/skill-name`） |
| **内容风格** | 约束和禁止事项 | 操作步骤和能力描述 |
| **类比** | "交通法规" | "驾驶技能" |

#### 内置技能示例

- **Web Search**：联网搜索最新信息
- **Codebase Search**：语义化代码库检索
- **Doc Indexing**：在线文档索引和查询
- **File Edit**：多文件精确编辑
- **Terminal Execute**：Shell 命令执行

### 4.5 子代理（Sub-agents）

子代理是可以**自主运行的专用 AI Agent**，负责某个持续性的或专业化的任务。

#### 典型应用场景

| 子代理类型 | 职责 |
|-----------|------|
| **代码审查员** | 持续巡逻代码库，发现问题并提出建议 |
| **测试生成器** | 为指定模块自动生成单元测试 |
| **文档撰写者** | 根据 API 定义自动生成文档 |
| **Bug 修复者** | 定位并修复报告的缺陷 |

#### 多智能体协作示例

以"旅行规划"场景为例的多 Agent 协作架构：

```
用户请求: "帮我规划从纽约到旧金山的行程"
           │
           ▼
┌─────────────────────┐
│  Trip Planner Agent │ ← 总指挥：拆解任务、协调子代理
│     (主 Agent)      │
└────────┬────────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌────────┐ ┌────────┐
│Flight  │ │ Hotel  │
│Research│ │Research│
│ Agent  │ │ Agent  │
└────────┘ └────────┘
(航班研究) (酒店研究)
```

### 4.6 钩子（Hooks）

钩子系统（Cursor 1.7+）让你能够使用**自定义脚本来观察、控制和扩展 Agent 循环**。

#### 技术原理

- 钩子是**独立进程**，通过 stdio 使用 JSON 进行双向通信
- 在 Agent 循环的定义阶段**之前或之后**运行
- 可以**观察、阻止或修改** Agent 行为

#### 钩子的能力

| 能力 | 示例 |
|------|------|
| **编辑后格式化** | 代码保存后自动运行 Prettier/ESLint |
| **事件分析** | 记录 Agent 操作日志用于后续分析 |
| **敏感信息扫描** | 检测 PII 或机密信息的泄露风险 |
| **高风险操作门禁** | 阻止 SQL 写入、文件删除等危险操作 |
| **子代理控制** | 控制 subagent (Task 工具) 的执行权限 |
| **上下文注入** | 在会话开始时注入额外上下文信息 |
| **窗口管理** | Agent 回答完成后自动切回之前的窗口 |

#### 生命周期事件

| 事件 | 触发时机 |
|------|----------|
| `beforeSubmitPrompt` | 用户向 Agent 提交问题时 |
| `afterAgentResponse` | Agent 完成回答后 |

#### 兼容性

Cursor 支持从 **Claude Code** 等第三方工具加载钩子。详见 Third Party Hooks 文档。

### 4.7 MCP（Model Context Protocol）

MCP 是一种让 LLM 与**外部工具和数据源**打通的标准协议。

#### MCP 的核心价值

1. **顺畅的上下文提供**：不再需要复制粘贴，系统自动搜索和提取私有上下文
2. **增强 Agent 自主性**：不仅可以撰写代码，还能调用外部服务

#### 通过 MCP 可以接入的能力

- 外部数据库查询
- 内部 API 调用
- 云存储文件访问
- 第三方 SaaS 服务集成
- 自定义工具服务

#### 配置方式

在 Cursor Settings → MCP 中添加 MCP Server 配置即可。

---

## 五、Agent 运行时与部署

### 5.1 概览

Cursor Agent 不仅能在本地 IDE 中运行，还支持多种部署方式：

| 运行时 | 说明 | 适用场景 |
|--------|------|----------|
| **本地工作站** | 在 Cursor IDE 内运行 | 日常开发 |
| **移动端** | 移动设备上的轻量 Agent | 移动办公 |
| **云端 (Cloud Agents)** | Cursor 托管的云环境 | 异步自动化任务 |
| **自托管** | 自己的服务器上运行 | 数据敏感/合规要求 |
| **Google Cloud Run** | GCR 上的无服务器部署 | 弹性伸缩 |
| **远程 SSH** | 通过 SSH 连接远程机器 | 远程开发 |

### 5.2 设置（Settings）

Agent 设置涵盖以下维度：

- **模型选择**：默认使用哪个模型
- **行为偏好**：是否自动接受编辑、是否署名等
- **权限配置**：工具使用权限范围
- **隐私设置**：数据上传策略

### 5.3 能力（Capabilities）

Agent 的核心能力矩阵：

| 能力域 | 具体能力 |
|--------|----------|
| **代码理解** | 全库索引、RAG 语义搜索、跨文件引用分析 |
| **代码生成** | 多文件编辑、增量修改、重构 |
| **代码执行** | 终端命令运行、测试执行、构建 |
| **信息获取** | Web 搜索、文档查阅、API 查询 |
| **版本控制** | Git 操作、PR 管理、Code Review |

### 5.4 我的机器（My Machine）

"我的机器"模式让 Agent 直接在你的开发环境中运行，拥有完整的文件系统和工具链访问权限。

### 5.5 自托管智能体（Self-hosted Agents）

对于有数据安全或合规要求的组织，Cursor 支持**完全自托管**的 Agent 部署：

- 在自己的基础设施上运行 Agent Runtime
- 数据不离开企业网络
- 完整的控制权和审计能力

### 5.6 Google Cloud Run

Cursor Agent 可以部署到 Google Cloud Run 上：

- 无服务器架构，按需自动扩缩容
- 适合事件驱动的自动化场景
- 与 GCP 生态深度集成

### 5.7 Bugbot

**Bugbot** 是 Cursor 的自动化缺陷处理 Agent：

- 监控代码仓库中的 Issue 和异常
- 自动尝试复现和定位问题
- 生成修复方案并创建 PR
- 支持 PagerDuty 事件自动触发

### 5.8 自动化（Automation）

Cursor 的自动化框架实现了**异步 Agent 工程**：

- 不再依赖人类提示来启动智能体
- Agent 自动运行，仅在需要时请求人类介入
- 系统每小时可运行数百次自动化任务
- 适用场景：代码审查、事件响应、持续集成

### 5.9 安全 Agents（Secure Agents）

针对安全敏感场景的安全强化 Agent：

- **批准智能体（Approval Agents）**：敏感操作前需要人工审批
- **安全与网络安全**：内置安全扫描能力
- **最小权限原则**：Agent 仅获得完成任务所需的最小权限

### 5.10 最佳实践（Best Practices）

基于社区经验总结的关键实践：

1. **全面拥抱"智能体集群"模式**：并行运行多个 Agent 处理不同任务
2. **善用 /worktree 与 /best-of-n**：探索多种实现方案并选优
3. **设定清晰的规则**：5-10 条高质量规则 > 50 条模糊规则
4. **逐个文件处理**：分块进行更有效率
5. **先写测试再写代码**：TDD 方式保证质量
6. **始终手动评审**：不要盲目接受 AI 输出

---

## 六、集成系统

Cursor 支持与主流开发工具和平台的深度集成。

### 6.1 集成概览

| 类别 | 支持的平台 |
|------|-----------|
| **通讯协作** | Slack、Microsoft Teams |
| **项目管理** | Jira、Linear |
| **代码托管** | GitHub、GitLab、Azure DevOps、Bitbucket |
| **IDE 工具** | JetBrains、Xcode |
| **其他** | 深度链接（Deep Links） |

### 6.2 Slack 集成

- 在 Slack 频道中直接与 Cursor Agent 交互
- 将任务委派给 Agent
- Agent 完成后在 Slack 中通知结果

### 6.3 Microsoft Teams

类似 Slack 的 Teams 集成，在企业通讯工具中使用 Cursor Agent。

### 6.4 Jira 集成

- 将 Jira Issue 委派给 Cursor Agent
- Agent 分析需求后自动编码实现
- 完成后更新 Issue 状态并关联 PR

### 6.5 Linear 集成（重点介绍）

Linear 集成是 Cursor Cloud Agents 的典型使用场景：

**设置流程**（需要管理员权限）：
1. 前往 Cursor 集成页面，点击 Linear 旁边的 Connect
2. 连接 Linear 工作区并选择团队
3. 点击 Authorize 授权
4. 连接 GitHub 并选择默认仓库
5. 启用按用量计费
6. 确认隐私设置

**使用方法**：
- **委派事项**：打开 Linear 事项 → 负责人字段选择 "Cursor"
- **提及 Agent**：在评论中 @Cursor 来指派新任务或补充说明
- **工作流**：Cloud Agents 在 Linear 中显示实时状态，完成后自动创建 PR

示例：`@Cursor 修复上面描述的身份验证问题`

### 6.6 GitHub / GitLab / Azure DevOps / Bitbucket

- AI 驱动的 Git 功能增强
- **自动生成提交消息**：暂存更改后点击火花图标，根据 diff 和仓库历史生成
- **提交署名**：默认开启，可在 Settings > Agent > Attribution 中切换
- **PR 增强**：支持通过 `gh pr create` 创建 Pull Request 时生成描述
- **团队级署名管理**：Admin Dashboard > Settings 可为整个团队开启/关闭

### 6. JetBrains 集成

- 在 JetBrains IDE（IntelliJ IDEA、PyCharm、WebStorm 等）中使用 Cursor Agent
- 通过插件或深度链接方式集成

### 6.9 Xcode 集成

- 在 Apple Xcode 中使用 Cursor 的 AI 能力
- 适用于 iOS/macOS 开发场景

### 6.10 深度链接（Deep Links）

深度链接允许从外部应用直接跳转到 Cursor 中的特定位置：
- 从浏览器跳转到特定文件和行号
- 从 Issue 跳转到相关代码
- 从通知跳转到对应的 Agent 会话

---

## 七、SDK 开发工具包

### 7.1 TypeScript SDK

Cursor 于 2026 年 4 月正式发布了 **@cursor/sdk**，这是一个 TypeScript 原生的 SDK（公测阶段），让你可以从自己的代码中直接调用 Cursor 的 AI Agent[1][2][3]。

#### 核心特性

- **统一接口**：封装了本地和云端运行时，代码写法相同
- **三种运行时模式**：

| 运行时 | 说明 | 适用场景 |
|--------|------|----------|
| **Local** | 在你的 Node 进程中内联运行 Agent | 本地脚本、CLI 工具 |
| **Cloud** | 在 Cursor 托管的云沙箱 VM 中运行 | 服务器端、自动化流水线 |
| **混合** | 本地开发 + 云端部署 | 完整应用开发 |

#### 快速开始

```typescript
// 安装
// npm install @cursor/sdk
// 需要 Node.js 18+ 和 Cursor API Key

import { Agent } from "@cursor/sdk";

const agent = await Agent.create({
  apiKey: process.env.CURSOR_API_KEY!,
  model: { id: "composer-2" },
  local: { cwd: process.cwd() }
});

const run = await agent.send("列出当前目录的文件结构，用树状图表示");

for await (const event of run.stream()) {
  if (event.type === "text") {
    process.stdout.write(event.text);
  }
}

agent.close();
```

#### 云端模式示例（自动创建 PR）

```typescript
const agent = await Agent.create({
  cloud: {
    repos: [{ url: "https://github.com/our-org/api", startingRef: "main" }],
    autoCreatePR: true,
  },
});
```

#### 获取 API Key

1. 打开 cursor.com/dashboard/integrations
2. 登录后点击 Create API Key
3. 复制并保存 Key

#### SDK 功能清单

- ✅ Agent 生命周期管理（创建、发送、流式响应、关闭）
- ✅ 流式事件监听（text、tool_use、status 等）
- ✅ MCP 接入支持
- ✅ 错误类型和处理
- ✅ 本地和云端统一 API
- ✅ 多模型支持（Composer、Claude、GPT 等）

#### 官方资源

- **文档站**：cursor.com/docs/sdk/typescript
- **Cookbook 仓库**：github.com/cursor/cookbook（含 4 个起手项目）
  - Quickstart（快速开始）
  - Coding Agent CLI（编码 Agent 命令行工具）
  - app-builder（Web 端原型工具）
  - Agent 驱动的看板应用

### 7.2 Python SDK

Python 版本的 SDK 目前仍在开发中，尚未正式发布。请关注官方更新通知。

---

## 八、命令行界面 CLI

### 8.1 概述

**Cursor CLI** 是 Cursor 推出的命令行工具，完全按照 Claude Code 的交互范式设计，让你可以在**任意终端**中使用 Cursor 的 AI 编程能力，不再受限于 Cursor IDE 本身[4][5]。

#### 为什么需要 CLI？

| 痛点 | CLI 解决方案 |
|------|-------------|
| 只能在 Cursor IDE(VS Code)里运行 | 在任意终端使用 |
| 开发微信小程序等需要特定 IDE 时无法使用 | CLI 可配合任何 IDE |
| 无法集成到 CI/CD 流水线 | Headless 模式完美适配 |
| Claude Code 抢占终端市场 | Cursor CLI 正面竞争 |

### 8.2 安装

```bash
# 通过 npm 安装（推荐）
npm install -g @cursor/cli

# 或通过 Cursor 官方渠道安装
# 访问 cursor.com/downloads 获取
```

### 8.3 核心能力

| 能力 | 说明 |
|------|------|
| **Shell 交互模式** | 在终端中以对话方式与 Agent 交互 |
| **Headless / CI 模式** | 无头模式，适合 CI/CD 流水线和脚本自动化 |
| **ACP 协议支持** | Agent Control Protocol，可与 JetBrains、Xcode 等 IDE 配合 |
| **文件编辑** | 直接在终端中编辑项目文件 |
| **代码库理解** | 索引和理解本地代码库 |
| **命令执行** | 运行 shell 命令并处理输出 |

### 8.4 使用方式

#### 交互式 Shell 模式

```bash
# 启动 Cursor CLI 交互模式
cursor

# 或
cursor shell
```

进入后可以直接输入自然语言指令，与 Agent 对话。

#### Headless / CI 模式

```bash
# 非交互模式，适合脚本和 CI
cursor -p "修复 src/auth.ts 中的鉴权bug" --output diff.patch

# 直接执行单条指令
cursor ask "这个项目的入口文件是什么？"

# 流式输出
cursor stream "重构 UserService 类"
```

### 8.5 CLI 子命令详解

| 命令 | 说明 |
|------|------|
| `cursor` / `cursor shell` | 进入交互式 Shell 模式 |
| `cursor ask "<question>"` | 单次问答 |
| `cursor -p "<prompt>"` | 非交互模式执行 prompt |
| `cursor stream "<prompt>"` | 流式输出模式 |
| `cursor --help` | 查看完整帮助信息 |

### 8.6 ACP（Agent Control Protocol）

ACP 是 Cursor 定义的控制协议，允许外部 IDE 和工具与 Cursor CLI 通信：

- **JetBrains 集成**：通过 ACP 在 IntelliJ/WebStorm/PyCharm 中使用 Cursor Agent
- **Xcode 集成**：在 Apple Xcode 中接入
- **通用接口**：任何支持 ACP 的工具都可以接入

### 8.7 参考文档

完整的 CLI 参数和配置选项请参阅 Cursor 官方文档的 CLI 参考手册。

---

## 九、团队与企业版

### 9.1 概述

Cursor 提供完整的团队和企业解决方案，满足组织的协作、管理和合规需求。

### 9.2 团队版（Team）

**适用对象**：小型团队和成长型公司

| 特性 | 说明 |
|------|------|
| **团队管理** | 成员邀请、角色分配 |
| **计费模式** | 按人数比例付费，仅计算成员在职期间的费用 |
| **域匹配** | 启用后，匹配邮箱域名的用户无需邀请即可加入 |
| **共享规则** | 团队级 Rules 统一管理 |
| **使用分析** | 团队成员的使用情况统计 |

**创建团队步骤**：
1. 前往 Console，点击"升级到团队版"
2. 填写团队信息（名称、计费周期）
3. 邀请成员（可选启用域匹配）

### 9.3 企业版（Enterprise）

**适用对象**：大型企业和有合规需求的组织

| 特性 | 说明 |
|------|------|
| **SSO 单点登录** | 支持 SAML/OIDC 企业身份认证 |
| **SCIM** | 自动化用户账号的开通和回收 |
| **审计日志（Audit Log）** | 完整的操作追溯记录 |
| **访问控制** | 基于角色的细粒度权限管理 |
| **数据安全** | 企业数据不用于模型训练 |
| **专属支持** | 优先技术支持通道 |
| **自定义配置** | 灵活的企业级策略配置 |

### 9.4 安全 Agents（企业安全）

企业版特别强调的安全性功能：

- **批准智能体**：敏感操作必须人工审批后才执行
- **安全与网络策略**：网络访问控制、数据加密
- **Agent 署名**：所有 AI 生成的代码均带署名标识
- **合规报告**：满足 SOC2、GDPR 等合规要求

---

## 十、模型参考

### 10.1 当前支持的完整模型列表

截至 2026 年 7 月，Cursor 支持以下模型（按提供商分组）：

#### Anthropic 系列

| 模型 | 默认上下文 | 最大上下文 | 特点 |
|------|-----------|-----------|------|
| Claude Opus 4.8 | 300k | 1M | 最强推理能力，适合复杂架构设计 |
| Claude Sonnet 5 | 200k | 1M | 速度与质量的平衡之选 |
| Claude Fable 5 | 300k | 1M | 针对长文本和创意写作优化 |

#### OpenAI 系列

| 模型 | 默认上下文 | 最大上下文 | 特点 |
|------|-----------|-----------|------|
| GPT-5.5 | 272k | 1M | 全面能力强，通用性好 |
| GPT-5.3 Codex | 272k | - | 专精代码生成 |

#### Google 系列

| 模型 | 默认上下文 | 最大上下文 | 特点 |
|------|-----------|-----------|------|
| Gemini 3.1 Pro | 200k | 1M | 多模态能力强 |
| Gemini 3.5 Flash | 200k | 1M | 低延迟高速度 |

#### Cursor 自研系列

| 模型 | 默认上下文 | 最大上下文 | 特点 |
|------|-----------|-----------|------|
| Composer 2.5 | 200k | - | Cursor 自研，专为代码优化 |

#### 其他

| 模型 | 默认上下文 | 最大上下文 | 提供商 |
|------|-----------|-----------|--------|
| Grok Build 0.1 | 256k | - | SpaceX AI (xAI) |

### 10.2 模型选择建议

| 场景 | 推荐模型 | 理由 |
|------|----------|------|
| 日常编码 | Composer 2.5 / Claude Sonnet 5 | 速度快、性价比高 |
| 复杂架构设计 | Claude Opus 4.8 | 推理能力最强 |
| 大规模代码库 | Claude Fable 5 / GPT-5.5 | 长上下文优势 |
| 快速原型 | Gemini 3.5 Flash | 最低延迟 |
| 代码专项 | GPT-5.3 Codex | 代码生成专精 |

---

## 十一、最佳实践与建议

### 11.1 新手起步（Top 5）

1. **从快速开始入手**：跟着官方 Quickstart 完成第一次 AI 编码
2. **设定项目规则**：使用 `/generate rules` 或手动创建 `.cursorrules`
3. **学会 Plan 模式**：大任务先用 Plan 模式规划再动手
4. **善用 Tab 补全**：Cursor Tab 智能补全是最高频使用的功能
5. **加入社区**：参与 Discord/论坛交流，学习他人经验

### 11.2 进阶技巧（Top 10）

1. **精确提示词**：遵循"技术栈 + 行为要求 + 限制条件"公式
2. **逐文件处理**：一次专注一个文件，生成→测试→评审
3. **TDD 工作流**：先写测试再让 AI 补代码
4. **利用 /worktree**：在不同分支中并行探索方案
5. **使用 /best-of-n**：多模型对比选最优解
6. **配置 Hooks**：自动化格式化和质量检查
7. **安装 Team Kit**：17 个官方工作流即装即用
8. **尝试 CLI**：在终端和 CI/CD 中使用 Cursor
9. **探索 SDK**：用 TypeScript 脚本调度 Agent
10. **设置 Linear/Jira 集成**：实现 Issue → 代码的自动化流转

### 11.3 团队协作建议

1. **建立团队级 Rules**：统一编码规范和 AI 行为
2. **启用提交署名**：追踪 AI 生成的代码
3. **配置审批流程**：敏感操作人工确认
4. **利用 Cloud Agents**：异步自动化常规任务
5. **定期审查使用分析**：优化团队效率

---

## 十二、附录：快捷键速查表

### 核心快捷键

| 快捷键（Win/Linux） | 快捷键（Mac） | 功能 |
|---------------------|---------------|------|
| `Ctrl+I` | `⌘I` | 打开 Agent 聊天面板 |
| `Ctrl+K` | `⌘K` | 行内 AI 补全（Inline Chat） |
| `Ctrl+L` | `⌘L` | 打开 AI 助手对话 |
| `Tab` | `Tab` | 接受 AI 补全建议 |
| `Ctrl+Shift+P` | `⇧⌘P` | 命令面板 |
| `Ctrl+Shift+Space` | `⇧⌘Space` | 语音输入模式 |
| `Ctrl+/` | `⌘/` | 切换注释 |
| `Ctrl+S` | `⌘S` | 保存文件 |

### Agent 相关

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+I` | 打开/聚焦 Agent 面板 |
| `Enter` (在 Agent 中) | 发送消息给 Agent |
| `Esc` (在 Agent 中) | 取消当前操作 |
| `/` (在 Agent 中) | 打开斜杠命令菜单 |

### 斜杠命令（Slash Commands）

| 命令 | 功能 |
|------|------|
| `/generate rules` | 自动生成项目规则 |
| `/add-plugin <name>` | 安装插件 |
| `/worktree` | 创建隔离的 Git Worktree |
| `/best-of-n` | 多模型并行对比 |
| `/plan` | 进入 Plan 模式 |

---

## 十三、进阶：如何让 Cursor 的能力比肩 Codex

> **核心命题**：Cursor 与 OpenAI Codex（或 Claude Code、GitHub Copilot Workspace 等竞品）相比，并非"谁更强"的零和博弈，而是**工具链深度与使用方法论**的差异。Cursor 的 Agent 架构 + 自研 Composer 模型 + 丰富的自定义生态，使其在正确配置下完全可以达到甚至超越 Codex 级别的编码生产力。本章将从**模型策略、提示工程、工作流设计、规则体系、多智能体协作**五个维度，系统性地讲解如何将 Cursor 调教到"比肩 Codex"的水准。

### 13.1 理解 Cursor vs Codex 的本质差异

| 维度 | OpenAI Codex / Claude Code | Cursor（正确配置后） |
|------|---------------------------|---------------------|
| **定位** | 命令行/API 驱动的编码 Agent | IDE 深度集成的 AI 编码环境 |
| **模型** | 单一提供商（OpenAI/Anthropic） | 多模型混合（9+ 模型可选） |
| **上下文感知** | 需手动提供文件列表 | 自动索引全代码库 + RAG |
| **编辑能力** | 通过 API/CLI 编辑文件 | Tab 补全 + Inline Chat + Agent 三层编辑 |
| **自定义** | System Prompt + 少量配置 | Rules/Skills/MCP/Hooks/Sub-agents 五维定制 |
| **速度** | 取决于所选模型 | Composer 自研模型可达 250 tok/s（4x 同级） |
| **协作** | 主要单人使用 | Cloud Agents + Linear/Jira 集成 + 团队 Rules |

**关键洞察**：Codex 的优势在于 OpenAI 的 GPT 系列模型原生能力，而 Cursor 的优势在于**将 AI 深度嵌入整个开发工作流**——从补全到 Agent 到 CI/CD，形成闭环。要让 Cursor 比肩 Codex，关键不在于换一个更强的模型，而在于**最大化发挥 Cursor 独有的架构优势**。

### 13.2 模型策略：选对模型 = 事半功倍

#### 13.2.1 Composer 系列：Cursor 的秘密武器

Composer 是 Cursor 全自研的编程专用大模型，是让 Cursor 区别于所有"套壳"AI 编辑器的核心竞争力：

| 版本 | 核心突破 | 生成速度 | 定位 |
|------|---------|----------|------|
| **Composer 1.0** | 首代自研，专为低延迟 Agent 编码优化 | ~125 tok/s | 日常编码主力 |
| **Composer 2.0** | 超越 Claude Opus 4.6 和 GPT-5.4 低配模式 | ~200 tok/s | 复杂任务 |
| **Composer 2.5** | 基于 Kimi K2.5 训练，强化长任务稳定性与复杂指令遵循 | ~250 tok/s | **当前最强** |

**为什么 Composer 是"比肩 Codex"的关键？**

1. **速度碾压**：250 tokens/秒 的生成速度意味着大多数 Agent 回合在 **30 秒内完成**，而同等智能水平的其他模型需要 2-4 分钟
2. **代码库原生训练**：Composer 在训练过程中可使用覆盖整个代码库的语义搜索工具，因此在理解大型代码库方面显著强于通用模型
3. **自总结技术（Self-Summarization）**：当任务数据量超过上下文窗口时，Composer 能自动将信息压缩为不超过限制的形式
4. **Agent 原生**：从第一天起就是为 Agent 场景设计的，而非事后适配

#### 13.2.2 多模型混合策略

不要只用一个模型！Cursor 的真正威力在于**按场景切换模型**：

```
┌─────────────────────────────────────────────────────┐
│              推荐的多模型组合策略                      │
├──────────┬──────────────────┬────────────────────────┤
│ 场景      │ 推荐模型         │ 配置方式                │
├──────────┼──────────────────┼────────────────────────┤
│ 日常补全  │ Composer 2.5    │ 设置为默认 Tab 模型     │
│ 行内编辑  │ Claude Sonnet 5 │ Ctrl+K 默认模型         │
│ Agent 任务│ Composer 2.5    │ Agent 面板默认模型       │
│ 复杂架构  │ Claude Opus 4.8 │ Plan 模式 /best-of-n   │
│ 快速查询  │ Gemini 3.5 Flash│ Ask 模式               │
│ 代码审查  │ Claude Sonnet 5 │ Review Agent           │
└──────────┴──────────────────┴────────────────────────┘
```

**实操建议**：
- 在 Settings → Models 中设置 **Auto Model**（v0.47+ 支持），让 Cursor 根据任务复杂度自动选择最合适的模型
- 对于关键任务，使用 `/best-of-n` 同时调用多个顶级模型并行编写，对比选出最优解
- Composer 作为默认 Agent 模型可以获得最佳的速度/质量平衡

### 13.3 提示工程进阶：从"能用"到"媲美 Codex"

#### 13.3.1 高效提示词的核心范式

很多开发者误以为要写出完美的提示词才能用好 AI，实际上这是一种**效率陷阱**：

```
❌ 低效范式（你当打字员）:
  你花大量精力写超长提示词 → AI 执行 → 你检查结果

✅ 高效范式（你当Reviewer）:
  提供PRD/需求文档 → 让AI自己生成方案和步骤 → AI逐步执行 → 你Review把关
```

#### 13.3.2 结构化表达框架

Cursor 的四大功能模块对应不同的提示策略：

| 模块 | 适用场景 | 提示词特点 | 示例 |
|------|----------|-----------|------|
| **Tab 补全** | 单行/短片段续写 | 无需提示，靠上下文 | 输入函数名自动补全实现 |
| **Inline Chat (Ctrl+K)** | 当前行/选中区域编辑 | 精简指令 | `// 用 React Hooks 重构这个类组件` |
| **Ask (Ctrl+L)** | 代码理解/问答 | 开放式问题 | `这个 auth middleware 的认证流程是什么？` |
| **Agent (Ctrl+I)** | 多文件/复杂任务 | 结构化需求描述 | 见下方模板 |

#### 13.3.3 Agent 模式的黄金提示模板

对于复杂任务（这是 Agent 发挥最大价值的场景），使用以下结构化模板：

```markdown
## 背景
[项目是什么，当前在做什么]

## 技术栈
- 前端: [框架 + 版本]
- 后端: [语言 + 框架 + 版本]
- 数据库: [类型 + 版本]
- 其他关键依赖: [...]

## 需求描述
[具体要做什么，包含验收标准]

## 约束条件
- 必须遵循的编码规范: [...]
- 不能使用的库/模式: [...]
- 性能要求: [...]
- 安全要求: [...]

## 参考文件
@src/components/Button.tsx  # 参考现有组件风格
@src/utils/api.ts          # 参考现有的 API 调用模式
@docs/api-spec.md          # API 规范文档

## 执行步骤建议（可选）
1. 先阅读 [关键文件] 理解现有架构
2. 制定修改计划
3. 逐步实施，每步完成后运行测试
```

> 💡 **关键技巧**：使用 `@` 命令引用具体文件作为上下文。Cursor 支持多种 @ 引用：
> - `@filename` — 引用特定文件
> - `@docs` — 引用在线文档
> - `@git` — 引用 Git 历史/diff
> - `@web` — 引用网页内容
> - `@folder` — 引用整个目录

### 13.4 上下文管理：精准控制 AI 的注意力范围

这是让 Cursor 输出质量**质的飞跃**的最重要技巧之一。

#### 13.4.1 Context Pills（上下文胶囊）

在 Agent 聊天窗口顶部，Cursor 会显示当前的**上下文胶囊**——即 AI 当前"看到"的范围。

**操作方法**：
- **添加上下文**：输入 `#文件名` 或拖拽文件到聊天框
- **移除上下文**：点击胶囊上的 × 移除不需要的文件
- **调整范围**：大型项目时只保留相关文件的上下文

**实战原则**：
- ✅ 处理大型项目时，利用上下文胶囊**精确限定** AI 关注范围
- ✅ 复杂任务中**分段提供上下文**，逐步引导 AI 完成
- ❌ 不要把整个代码库丢给 AI——噪音会严重降低输出质量

#### 13.4.2 四大功能模块的选择策略

| 任务类型 | 推荐模块 | 原因 |
|----------|----------|------|
| 写一行代码/补全函数 | **Tab** | 最快，无需思考 |
| 重构当前选中代码 | **Inline Chat (Ctrl+K)** | 精准作用于选中区域 |
| 理解代码逻辑/排查问题 | **Ask (Ctrl+L)** | 对话式探索，适合问答 |
| 创建新功能/跨文件修改 | **Agent (Ctrl+I)** | 可自主读写多个文件 |

> ⚠️ **常见错误**：用 Agent 模式做简单补全（杀鸡用牛刀），或用 Tab 模式做复杂功能开发（力不从心）。**选对模块 = 效率翻倍**。

### 13.5 规则体系：让 AI 成为你的"数字分身"

这是 Cursor 相比 Codex 最具差异化的优势——**Rules 系统**可以让你把团队的最佳实践"固化"为 AI 的行为准则。

#### 13.5.1 三层规则体系的正确用法

```
┌─────────────────────────────────────────────────┐
│              Cursor Rules 三层架构               │
│                                                 │
│  ┌─────────────┐                                │
│  │ Team Rules  │ ← 管理员通过 Dashboard 集中管理  │
│  │ (团队级)    │   全团队成员共享                 │
│  └──────┬──────┘                                │
│         ↓ 继承                                   │
│  ┌─────────────┐  ┌──────────────┐              │
│  │ .cursorrules│  │ .cursor/rules/│              │
│  │ (项目根目录)│  │ (项目规则目录)│              │
│  └─────────────┘  └──────────────┘              │
│         ↑                                       │
│  ┌──────┴──────┐                                │
│  │ User Rules  │ ← 个人全局设置                  │
│  │ (个人级)    │                                │
│  └─────────────┘                                │
└─────────────────────────────────────────────────┘
```

#### 13.5.2 高质量 .cursorrules 模板（直接可用）

以下是一个经过验证的高质量 `.cursorrules` 模板，适用于大多数项目：

```markdown
# Role & Background
你是一位有 10 年经验的 [领域] 工程师，精通 [核心技术栈]。

# Core Principles（核心原则）
- 优先使用类型注解，每个公开函数必须有完整的类型签名
- 每个函数添加 docstring，说明参数、返回值和可能的异常
- 异常处理必须包含日志记录，禁止裸 except
- 遵循 DRY 原则，重复代码超过 3 次必须抽取为公共模块

# Code Style（代码规范）
- 使用 ES Modules (import/export)，禁止 CommonJS (require)
- 解构导入优先: `import { foo } from 'bar'`
- 变量命名: camelCase; 文件名: kebab-case; 常量: UPPER_SNAKE_CASE
- 每行不超过 88 字符
- 缩进: 2 spaces, no tabs

# Architecture Constraints（架构约束）
- 所有组件必须是函数式组件 + Hooks（禁止 class 组件）
- 状态管理统一使用 Zustand（禁止 Redux/Context 滥用）
- API 调用必须使用封装的 fetchClient（禁止直接 fetch）
- 路由定义放在 src/routes/ 目录
- 类型定义放在 src/types/ 目录

# Workflow Requirements（工作流要求）
- 每次修改后必须运行 typecheck (`npm run typecheck`)
- 写新功能前先写测试 (TDD)
- Keep functions under 50 lines
- PR 描述必须包含: 改动原因、改动内容、测试方法

# Commands
- `npm run build`: Build the project
- `npm run typecheck`: Run TypeScript checker
- `npm run test`: Run tests (prefer single test files for speed)
- `npm run lint`: Run ESLint

# Forbidden Patterns（禁止模式）
- ❌ 禁止使用 var 关键字
- ❌ 禁止使用 any 类型（除非有明确注释说明原因）
- ❌ 禁止直接操作 DOM（使用框架提供的 API）
- ❌ 禁止在组件内部定义组件（提取到独立文件）
```

#### 13.5.3 Rules 的三种匹配模式

| 模式 | 触发方式 | 适用场景 |
|------|----------|----------|
| **Auto Attached** | 根据文件后缀/路径模式自动匹配 | 通用规范（如"所有 .ts 文件使用严格模式"） |
| **Agent Request** | Agent 判断是否需要该规则 | 条件性规则（如"仅在修改 API 时应用安全规范"） |
| **Manual** | 手动 `@rule_name` 引用 | 特殊场景的低频规则 |

### 13.6 Agent 模式高级技巧：释放全部潜力

#### 13.6.1 Agent 的七大高级能力（Cursor 最新版本）

根据最新版本更新，Agent 模式已具备以下企业级能力：

| 能力 | 说明 | 实战价值 |
|------|------|----------|
| **终端命令执行** | 直接在 Agent 内运行 shell 命令 | 自动 build/test/lint 并修复错误 |
| **后台命令运行** | 命令可在后台持续运行 | 适合启动 dev server 后继续编码 |
| **命令可编辑** | 运行前的命令可修改确认 | 防止危险命令误执行 |
| **Linter 错误读取** | 自动检测 linter 错误并修复 | 保持代码质量一致性 |
| **Yolo 模式** | Agent 可自动运行终端命令无需确认 | 信任模式下极速迭代 |
| **自动保存** | 更改自动写入磁盘 | 不再担心丢失编辑 |
| **并行多点编辑** | 同时编辑多个位置 | 大规模重构效率提升 10x |

#### 13.6.2 Yolo 模式的正确打开方式

Yolo 模式（`⇧⌘Y` 或在 Agent 设置中开启）让 Agent 可以**自主运行终端命令而不需要人工确认每一步**。

**适合 Yolo 的场景**：
- ✅ 新建项目的脚手架搭建
- ✅ 运行测试套件并修复失败用例
- ✅ 格式化和 lint 修复
- ✅ 在干净的 Docker 容器/VM 中实验

**不适合 Yolo 的场景**：
- ❌ 生产数据库迁移
- ❌ 删除文件或目录
- ❌ 发送邮件/调用外部 API
- ❌ 修改 Git 远程历史

#### 13.6.3 /worktree + /best-of-n：探索 vs 决策的组合拳

这是 Cursor 独有的两大"杀手级"功能：

**`/worktree`（Git Worktree 隔离沙盒）**：
```
正常流程:                    /worktree 流程:
主分支 → 直接改代码           主分支 → 创建 worktree 分支
↓                             ↓
改坏了? 手动回滚               worktree 里随意实验
                              ↓
                           选定方案后合回主分支
```
- 每个 worktree 是独立的 Git 分支 + 工作目录
- 可以同时存在多个 worktree，每个尝试不同方案
- 实验结束后选择最好的那个，其余丢弃

**`/best-of-n`（多模型并行对比）**：
- 同时调用 N 个顶级模型（如 Claude Opus + GPT-5.5 + Composer）
- 每个模型在独立 worktree 中编写自己的实现
- 最终对比所有方案的代码质量和测试结果
- 选择最优解合并

**组合使用**：先用 `/worktree` 创建隔离环境，再用 `/best-of-n` 让多个模型各自在不同 worktree 中实现，最后对比选优。这是目前 AI 编程领域**最高效的方案探索方法**。

### 13.7 多智能体协作：超越单 Agent 的天花板

当任务复杂度超过单个 Agent 的处理能力时，多智能体协作是唯一出路。

#### 13.7.1 总指挥 + 专家子代理模式

```
用户需求
  │
  ▼
┌──────────────────┐
│  Orchestrator    │ ← 总指挥 Agent（你或主 Agent）
│  (任务拆解+调度)  │
└────┬─────┬───────┘
     │     │
     ▼     ▼
┌────────┐ ┌────────┐
│ Sub-   │ │ Sub-   │
│ Agent A│ │ Agent B│
│(前端)  │ │(后端)  │
└────────┘ └────────┘
```

**Cursor 中的实现方式**：
1. 使用 **Sub-agent 技能**创建专职 Agent（如"前端工程师"、"测试工程师"、"文档撰写者"）
2. 主 Agent 负责**任务分解**和**结果整合**
3. 各 Sub-agent 在独立上下文中并行工作
4. 通过共享的 Rules 确保输出风格一致

#### 13.7.2 典型协作场景配置

| 场景 | 主 Agent 职责 | 子代理配置 | 协作方式 |
|------|-------------|-----------|----------|
| **全栈功能开发** | 架构设计 + API 定义 | 前端 Agent + 后端 Agent + 测试 Agent | 主 Agent 定义接口契约，子代理并行实现 |
| **代码审查流水线** | 审查调度 + 最终决策 | 安全审查 Agent + 性能审查 Agent + 风格审查 Agent | 各维度并行审查，汇总报告 |
| **重构大作战** | 重构规划 + 风险评估 | 逐模块 Refactor Agent | 按依赖图顺序执行 |
| **文档生成** | 文档结构规划 | API 文档 Agent + 用户指南 Agent + 示例 Agent | 分区负责，统一格式 |

### 13.8 Hooks 自动化：构建质量护城河

Hooks 是 Cursor 1.7+ 引入的"游戏规则改变者"——它让你可以用**自定义脚本完全控制 Agent 的行为循环**。

#### 13.8.1 必配的 5 个 Hook 场景

| Hook 场景 | 触发时机 | 实现效果 | 配置难度 |
|-----------|----------|----------|----------|
| **编辑后自动格式化** | `afterEdit` | 每次 Agent 编辑后自动运行 Prettier | ⭐ 简单 |
| **保存时 Lint 检查** | `afterSave` | ESLint 错误自动反馈给 Agent 修复 | ⭐ 简单 |
| **敏感信息扫描** | `beforeSubmitPrompt` | 检测 PII/API Key 泄露风险 | ⭐⭐ 中等 |
| **测试自动运行** | `afterFileChange` | 修改测试文件后自动跑测试 | ⭐⭐ 中等 |
| **变更日志记录** | `afterAgentResponse` | 记录每次 Agent 操作到审计日志 | ⭐⭐ 中等 |

#### 13.8.2 Hook 配置示例（格式化 + Lint）

```jsonc
// .cursor/hooks.json
{
  "hooks": [
    {
      "event": "afterEdit",
      "command": "npx prettier --write ${file}",
      "description": "Auto-format after agent edits"
    },
    {
      "event": "afterSave",
      "command": "npx eslint --fix ${file}",
      "description": "Lint fix on save"
    }
  ]
}
```

### 13.9 MCP：打通外部世界的桥梁

MCP（Model Context Protocol）是让 Cursor Agent 获得超越纯编码能力的**关键扩展点**。

#### 13.9.1 通过 MCP 可以获得的能力

| MCP Server 类型 | 接入后 Agent 新增能力 | 典型工具 |
|----------------|---------------------|---------|
| **数据库** | 直接查询/修改数据库数据 | PostgreSQL MCP, SQLite MCP |
| **搜索引擎** | 联网获取最新信息 | Brave Search MCP, Google MCP |
| **文档** | 查阅在线 API 文档 | Notion MCP, Confluence MCP |
| **云服务** | 管理 AWS/GCP/Azure 资源 | AWS MCP, GCP MCP |
| **通讯** | 发送 Slack/Teams 消息 | Slack MCP, Teams MCP |
| **项目管理** | 读取/更新 Jira/Linear Issue | Jira MCP, Linear MCP |
| **代码仓库** | 操作 GitHub/GitLab PR | GitHub MCP, GitLab MCP |

#### 13.9.2 MCP 配置示例

```jsonc
// Settings → MCP → Add MCP Server
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", 
        "postgresql://user:pass@localhost:5432/mydb"]
    },
    "brave-search": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-brave-search"],
      "env": {
        "BRAVE_API_KEY": "your-api-key"
      }
    }
  }
}
```

配置完成后，Agent 就可以在对话中直接说："查一下数据库里 users 表的最新注册用户数量"，或者"搜索一下最新的 Next.js 15 Auth 最佳实践"。

### 13.10 从新手到大师的成长路线图

```
Level 1: 入门（第 1 周）
├── 学会 Tab 补全 + Ctrl+K 行内编辑
├── 安装 Team Kit 插件包
└── 创建第一个 .cursorrules 文件

Level 2: 熟练（第 2-4 周）
├── 掌握 Agent 模式 (Ctrl+I) 处理多文件任务
├── 学会 Plan 模式规划大功能
├── 配置 Auto Model 自动选模型
└── 开始使用 @docs @git @web 丰富上下文

Level 3: 进阶（第 1-3 月）
├── 精通 Rules 三层体系（User/Project/Team）
├── 配置 Hooks 自动化质量门禁
├── 使用 /worktree 并行探索方案
├── 安装 MCP Servers 打通外部数据源
└── 建立 TDD 工作流（先测后写）

Level 4: 大师（第 3 月+）
├── 设计多智能体协作架构
├── 使用 /best-of-n 多模型对比选优
├── 配置 Cloud Agents + Linear/Jira 自动化流转
├── 使用 SDK (@cursor/sdk) 构建 Agent 工具链
├── 建立团队级 Rules + 审批流程
└── 贡献自定义 Skills/MCP 给社区
```

### 13.11 总结：让 Cursor 比肩 Codex 的 12 条黄金法则

| # | 法则 | 为什么有效 |
|---|------|-----------|
| 1 | **以 Composer 2.5 为默认 Agent 模型** | 4x 速度 + 代码库原生理解 = 最高性价比 |
| 2 | **建立精炼的 Rules 体系（5-10 条）** | 消除 AI 幻觉，保证输出一致性 |
| 3 | **用 Context Pills 精准控制上下文** | 垃圾进垃圾出，精准上下文 = 精准输出 |
| 4 | **选对四大模块（Tab/Inline/Ask/Agent）** | 正确的工具做正确的事 |
| 5 | **大任务必用 Plan 模式先行规划** | 减少返工，提高一次成功率 |
| 6 | **善用 /worktree + /best-of-n 组合拳** | 并行探索 + 多模型对比 = 最优解 |
| 7 | **TDD 工作流：先写测试再写代码** | 给 AI 套上"紧箍咒"，质量有保障 |
| 8 | **配置 Hooks 自动化质量检查** | 把人工 Review 的工作自动化 |
| 9 | **接入 MCP 打通外部数据源** | 让 Agent 不再是"信息孤岛" |
| 10 | **建立多智能体协作体系** | 突破单 Agent 的能力天花板 |
| 11 | **角色转变：从"打字员"到"Reviewer"** | 让 AI 干活，你做决策——这才是高效之道 |
| 12 | **持续迭代 Rules 和 Skills** | 你的 Cursor 配置应该随着项目成长而进化 |

---

## 参考文献

[1] Cursor 官方文档 - https://cursor.com/cn/docs
[2] Cursor SDK 发布公告 - https://cloud.tencent.com/developer/article/2695936
[3] Cursor SDK 上手指南 - https://blog.csdn.net/baidu_32885171/article/details/160708462
[4] Cursor CLI 详细教程 - https://www.cnblogs.com/javastack/p/19037169
[5] Cursor AI 安装使用详解 - https://blog.csdn.net/weixin_43796399/article/details/161790436
[6] Cursor Agent 概述 - https://download.csdn.net/blog/column/13043508/160533043
[7] Cursor 规则详解 - https://download.csdn.net/blog/column/13043508/160603046
[8] Cursor 钩子系统 - https://blog.csdn.net/shanghaiwren/article/details/160603202
[9] Cursor Linear 集成 - https://blog.csdn.net/shanghaiwren/article/details/160688909
[10] Cursor Team Kit - https://www.cnblogs.com/itech/p/19986762
[11] Cursor 3.0 发布 - https://blog.csdn.net/weixin_53237920/article/details/159906358
[12] Cursor Chat 三大模式解析 - https://blog.csdn.net/cooldream2009/article/details/155707453
[13] Cursor Rules 使用指南 - https://www.163.com/dy/article/JHBO2U680519EA27.html
[14] Cursor 12 条使用建议 - https://www.163.com/dy/article/JUVKPTNB0519EA27.html
[15] Cursor 完全教程 - https://www.cnblogs.com/ProsperousEnding/archive/2025/01/08/18660153.html
[16] Cursor MCP 详解 - https://www.163.com/dy/article/JT77KCR40511FQO9.html
[17] Cursor 多智能体协作实战 - https://blog.csdn.net/weixin_26899879/article/details/160871083
[18] Cursor 自动化智能体模式 - https://so.html5.qq.com/page/real/search_news?docid=70000021_31669aa48d417952
[19] Cursor 编码最佳实践 - https://blog.csdn.net/weixin_39326879/article/details/160861795
[20] Cursor 完整安装指南 - https://blog.csdn.net/weixin_43982687/article/details/148320268
[21] Cursor 高级使用技巧 - 上下文管理与智能补全 - https://blog.csdn.net/heiyeshuwu/article/details/145951401
[22] Cursor Agent 模式 7 大高级技巧详解 - https://zhuanlan.zhihu.com/p/13553491637
[23] 30 分钟掌握 Cursor 高效开发法 - https://new.qq.com/rain/a/20250917A01PK700
[24] 30 个提升 AI 编程效率的 Cursor 实用技巧 - https://www.sohu.com/a/877824899_121956422
[25] 15 条经验助你高效使用 Cursor AI 编程 - https://www.sohu.com/a/863872161_121798711
[26] Cursor 编码陷阱与 Rules 使用技巧 - https://download.csdn.net/blog/column/12477878/147549287
[27] Cursor Auto Model 与 Rules 进阶配置 - https://blog.csdn.net/qq_40653180/article/details/146463123
[28] Cursor Rules 使用全攻略 - https://blog.csdn.net/weixin_47339511/article/details/146804775
[29] .cursorrules 文件设置指南 - https://blog.csdn.net/xinxiyinhe/article/details/145730537
[30] Cursor Rules 快速上手 - https://blog.csdn.net/weixin_45764765/article/details/148229019
[31] Cursor 2.0 携自研模型 Composer 发布 - https://new.qq.com/rain/a/20251030A024Y600
[32] Cursor Composer 2 模型发布详情 - https://so.html5.qq.com/page/real/search_news?docid=70000021_36269bd1d6b39552
[33] Cursor Composer 2.5 基于 Kimi K2.5 训练 - https://so.html5.qq.com/page/real/search_news?docid=70000021_6256a0bc8ae90452

---

> **免责声明**：本指南基于 Cursor 官方文档及公开技术资料整理，仅供参考学习使用。Cursor 产品更新频繁，部分功能细节可能随版本迭代而变化。请以官方最新文档为准。
>
> **版本**：v1.1 | **最后更新**：2026-07-08 | **作者**：Deep Research Skill (Tabbit) | **v1.1 新增**：第十三章「进阶：如何让 Cursor 的能力比肩 Codex」（13 个子章节，12 条黄金法则）

