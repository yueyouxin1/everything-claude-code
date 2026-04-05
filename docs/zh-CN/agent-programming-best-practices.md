# Agent 编程最佳实践指南（2026-04 版）

> 目标：基于「公开网络资料 + everything-claude-code（ECC）项目实践」整理一份可落地、无歧义、跨工具可复用的 Agent 编程指南。  
> 日期基线：2026-04-05（UTC）。

---

## 0. 适用范围与术语

### 0.1 覆盖范围（主流工具）

本指南覆盖当前主流且有明确文档/实践沉淀的 Agent 编程工具与形态：

1. **Claude Code**（Anthropic）
2. **OpenAI Codex（CLI / App）**
3. **Cursor**
4. **GitHub Copilot（Chat / Code Review / CLI / Coding Agent）**
5. **Cline**
6. **Windsurf**（以规则文件兼容层为主）
7. **MCP 生态（协议层）**

> 说明：现实中工具更新很快，“覆盖所有”应理解为覆盖**主流生产链路**与**跨工具通用规范**，而不是穷举全网每一个新工具。

### 0.2 什么是 “Vibe Coding”

在工程语境下，“vibe coding”不等于“随意写代码”。主流团队采用的是：

- 以**自然语言意图驱动**为入口；
- 通过**规则文件 + 约束配置 + 测试门禁**把“vibe”工程化；
- 让 Agent 在可控边界内高效迭代，而不是无约束自由发挥。

---

## 1. 2026 主流 Vibe Coding 技巧（可直接执行）

## 1.1 规则先行：把“偏好”写成“可执行约束”

先写 AGENTS.md / 指令文件，再开始让 Agent 产出代码。

**最小可执行规则集（必须有）**：

- 技术栈与版本边界
- 目录边界（哪些目录可改，哪些禁止改）
- 测试与验收命令（如 `npm test`, `pnpm lint`, `pytest`）
- 安全底线（密钥、注入、鉴权、数据脱敏）
- 提交流程（commit 规范、PR 模板）

## 1.2 小步快跑 + 强验证环

每轮只让 Agent 处理一个最小闭环：

1. 目标（1 句话）
2. 改动（<= 3 文件优先）
3. 验证（明确命令）
4. 产出（diff + 风险点）

这比“一次性写完整功能”更稳定，回滚成本也更低。

## 1.3 先检索后生成（RAG / MCP first）

优先让 Agent 调用 docs / API / 代码库索引，再生成实现。  
这样可以显著降低“幻觉式实现”。

## 1.4 多 Agent 角色分工（而非单 Agent 全包）

主流做法：

- Planner：拆解任务、列风险
- Implementer：改代码
- Reviewer：做正确性/可维护性审查
- Security Reviewer：安全检查
- Test Runner：执行测试与覆盖率报告

ECC 的 agent-first 流程（planner / tdd-guide / code-reviewer / security-reviewer）就是该模式的标准化实现。

## 1.5 指令分层与优先级显式化

把规则分为：

- 全局层（个人默认风格）
- 仓库层（团队统一规范）
- 路径层（子目录差异化）

并显式声明冲突处理策略：**更近路径优先、同层避免冲突、冲突时以安全和测试规则优先**。

## 1.6 把“完成定义”写进提示词

每次任务都要求 Agent 返回：

- 变更文件列表
- 测试结果
- 未解决风险
- 回滚方案

“Done = 代码 + 验证 + 风险说明”，不是只交代码片段。

---

## 2. 各 Agent 编程工具差异与用法（重点）

## 2.1 一张表看差异

| 维度 | Claude Code | OpenAI Codex | Cursor | GitHub Copilot | Cline | Windsurf |
|---|---|---|---|---|---|---|
| 核心仓库规则文件 | AGENTS.md / CLAUDE.md（实践常见） | **AGENTS.md**（Codex 原生重点） | 常见为 `.cursor/rules/*` + AGENTS.md | `.github/copilot-instructions.md` + `.github/instructions/*.instructions.md` + AGENTS.md | `.clinerules/`，并可读 Cursor/Windsurf/AGENTS | `.windsurfrules`（生态兼容） |
| 路径级规则 | 支持（通过文件就近作用域） | 支持（项目文档搜索与 fallback） | 支持（规则文件组织） | 支持（`applyTo`） | 支持（条件规则） | 支持 |
| Hook 自动化 | 强 | 相对弱（以指令/配置为主） | 强 | 中（平台特性相关） | 中 | 中 |
| MCP | 强 | 强（`~/.codex/config.toml`） | 强（依赖生态接入） | 逐步增强 | 可接入 | 可接入 |
| 典型强项 | 终端代理开发流 | 本地/云一体 Agent 编码 | IDE 内高频交互 | PR/Review 与企业协作 | 多规则兼容与可控性 | 端到端 IDE 体验 |

> 关键判断：如果你的团队是多工具混用，**AGENTS.md + MCP + 测试门禁**是最稳的“最小公分母”。

## 2.2 Claude Code（建议用法）

- 把仓库级规范放在根目录 `AGENTS.md`。
- 对关键子系统（如 `apps/backend/`）可放置局部 `AGENTS.md` 覆盖细则。
- 结合 hooks 做提交前质量闸门（lint/test/security）。

## 2.3 OpenAI Codex（建议用法）

- 使用 `~/.codex/config.toml` 管理 sandbox、approval、MCP 等核心行为。
- 用 `AGENTS.md` 作为项目文档主入口；必要时配置 fallback 文件名。
- 多 Agent 任务使用 `.codex/agents/*.toml` 做角色拆分。

## 2.4 Cursor（建议用法）

- 团队规范放 AGENTS.md（跨工具共用），IDE 特定规则放 `.cursor/rules/`。
- 把“必须执行命令”写成可复制命令块，避免模糊措辞。
- 对前后端子目录拆分规则文件，减少互相污染。

## 2.5 GitHub Copilot（建议用法）

- 仓库级：`.github/copilot-instructions.md`
- 路径级：`.github/instructions/*.instructions.md` + `applyTo`
- Agent 级：`AGENTS.md`（可与上面并行使用）
- 注意不同 Copilot 功能对指令类型支持不同，且优先级明确（personal > repository > organization）。

## 2.6 Cline / Windsurf（建议用法）

- Cline 原生规则目录：`.clinerules/`
- Cline 可自动识别 `.cursorrules`、`.windsurfrules` 与 `AGENTS.md`，适合跨工具迁移。
- Windsurf 项目建议保留 `.windsurfrules`，同时维护 AGENTS.md 作为跨平台层。

---

## 3. Agent 编程统一标准规范（推荐团队标准）

## 3.1 指令文件标准（Instruction Standard）

### 必选

1. `AGENTS.md`（仓库根目录）
2. 子目录 `AGENTS.md`（仅在确有差异规则时新增）

### 可选（按工具扩展）

- `.github/copilot-instructions.md`
- `.github/instructions/<name>.instructions.md`
- `.codex/config.toml`
- `.codex/agents/*.toml`
- `.cursor/rules/*.md`
- `.clinerules/*.md`
- `.windsurfrules`

## 3.2 指令编写标准（强约束模板）

每个 AGENTS.md 都应包含以下 10 段（顺序固定）：

1. **Scope**：作用域目录
2. **Tech Stack**：语言、框架、版本
3. **Build & Test Commands**：必须执行命令
4. **Coding Rules**：命名、复杂度、文件长度、不可变约束
5. **Security Rules**：输入验证、密钥、鉴权、日志脱敏
6. **Data Rules**：迁移、回滚、兼容策略
7. **Review Checklist**：自检清单
8. **Git Workflow**：commit/branch/PR 规范
9. **Definition of Done**：完成条件
10. **Forbidden Actions**：禁止行为（删库、跳过测试、提交密钥等）

## 3.3 冲突处理标准

- **就近目录优先**（nearest AGENTS.md）
- **同层冲突禁止**（CI 阶段检测）
- **安全规则优先于风格规则**
- **验收命令优先于实现偏好**

## 3.4 可观测性标准

每次 Agent 任务输出必须包含：

- 目标与范围
- 改动文件
- 执行命令与结果
- 失败项与风险
- 下一步建议

---

## 4. 推荐目录结构（可直接落地）

```text
repo/
├─ AGENTS.md                               # 跨工具统一主规范（必选）
├─ docs/
│  └─ agent-playbook.md                    # 人类可读长文档（可选）
├─ .github/
│  ├─ copilot-instructions.md              # Copilot 仓库级指令（可选）
│  └─ instructions/
│     ├─ backend.instructions.md           # 路径规则（applyTo）
│     └─ frontend.instructions.md
├─ .codex/
│  ├─ config.toml                          # Codex 配置（sandbox/approval/MCP）
│  ├─ AGENTS.md                            # Codex 补充说明（可选）
│  └─ agents/
│     ├─ explorer.toml                     # 只读调研角色
│     ├─ reviewer.toml                     # 评审角色
│     └─ security.toml                     # 安全角色
├─ .cursor/
│  └─ rules/
│     ├─ common.md
│     ├─ backend.md
│     └─ frontend.md
├─ .clinerules/
│  ├─ common.md
│  └─ conditional/
│     ├─ backend.md
│     └─ frontend.md
├─ .windsurfrules                          # Windsurf 规则（可选）
├─ scripts/
│  ├─ verify.sh                            # lint+test+security 聚合脚本
│  └─ precommit.sh
└─ tests/
   ├─ unit/
   ├─ integration/
   └─ e2e/
```

---

## 5. AGENTS.md 写法（生产可用模板）

```markdown
# AGENTS.md

## 1) Scope
- This file applies to the entire repository.

## 2) Tech Stack
- Node.js 22, TypeScript 5.x, PostgreSQL 16
- Package manager: pnpm

## 3) Required Commands (must pass before commit)
- pnpm lint
- pnpm test
- pnpm typecheck

## 4) Coding Rules
- Prefer immutable updates; do not mutate shared state.
- Keep functions < 50 lines when possible.
- No deep nesting over 4 levels.

## 5) Security Rules
- Never hardcode secrets.
- Validate all external input with schema validation.
- Use parameterized queries only.

## 6) Data & Migration Rules
- Every schema change must include forward + rollback migration.
- Backward compatibility required for one minor version.

## 7) Review Checklist
- [ ] Tests added/updated
- [ ] Error handling complete
- [ ] No secret leakage
- [ ] Docs/comments updated where needed

## 8) Git Workflow
- Commit format: feat|fix|refactor|docs|test|chore: <summary>
- PR must include risk + rollback plan.

## 9) Definition of Done
- All required commands pass
- Critical path test coverage not reduced
- Security checklist passes

## 10) Forbidden Actions
- Do not skip tests to make CI pass.
- Do not modify production data manually.
- Do not remove logs/audits required by compliance.
```

---

## 6. 落地流程（团队 SOP）

1. **初始化**：创建根 `AGENTS.md`（先不追求全面，先可执行）
2. **工具接入**：按需加 `.codex/`、`.github/`、`.cursor/`、`.clinerules/`
3. **任务模板化**：统一 Prompt 模板（目标/范围/验收/风险）
4. **自动化门禁**：pre-commit + CI 强制 lint/test/security
5. **双周回顾**：统计 Agent 产出缺陷类型，更新 AGENTS.md

---

## 7. 常见误区与纠偏

### 误区 1：AGENTS.md 写成“价值观海报”

纠偏：必须包含可执行命令、可验证标准、禁止事项。

### 误区 2：所有规则都塞一个文件

纠偏：根规则 + 子目录规则分层；规则冲突要可解释。

### 误区 3：只看生成速度，不看回归风险

纠偏：把“测试通过 + 安全检查 + 回滚方案”设为完成条件。

### 误区 4：把 MCP 当作“可选插件”

纠偏：在多系统协作下，MCP 已是工具互操作的事实标准层。

---

## 8. 与 ECC 实践对齐的最小结论

- 以 `AGENTS.md` 作为跨工具统一入口最稳。
- 技能/命令/钩子是增强层，测试与安全闸门是底层保障。
- Codex、Cursor、Copilot、Cline/Windsurf 差异主要在“规则承载与执行机制”，不是工程原则本身。
- 真正的“vibe coding 最佳实践”不是更会写提示词，而是把提示词制度化为**可验证的工程流程**。

---

## 9. 参考资料（网络 + 项目）

### 网络资料（官方/一手文档优先）

1. OpenAI Codex 配置与参考：
   - [https://developers.openai.com/codex](https://developers.openai.com/codex)
   - [https://developers.openai.com/codex/config-reference](https://developers.openai.com/codex/config-reference)
   - [https://github.com/openai/codex/blob/main/docs/config.md](https://github.com/openai/codex/blob/main/docs/config.md)
2. GitHub Copilot 自定义指令：
   - [https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions)
   - [https://docs.github.com/en/copilot/concepts/prompting/response-customization](https://docs.github.com/en/copilot/concepts/prompting/response-customization)
   - [https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions)
3. Cline 规则体系：
   - [https://docs.cline.bot/customization/cline-rules](https://docs.cline.bot/customization/cline-rules)
4. MCP 官方规范：
   - [https://modelcontextprotocol.io/specification/draft/basic](https://modelcontextprotocol.io/specification/draft/basic)
   - [https://modelcontextprotocol.io/docs/learn/architecture](https://modelcontextprotocol.io/docs/learn/architecture)

### 项目内资料（everything-claude-code）

1. 根规范：`AGENTS.md`
2. 跨工具定位与对比：`README.md`、`docs/zh-CN/README.md`
3. Codex 专项补充：`.codex/AGENTS.md`、`.codex/config.toml`
4. Cursor 规则示例：`.cursor/rules/*`
5. 技能体系：`skills/` 与 `.agents/skills/`
