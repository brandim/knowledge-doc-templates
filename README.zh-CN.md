**中文** | [English](README.md)

# AI Coding 知识文档模板包

> 可复用的模板集合，用于在任何 Spring Boot（或类似）后端项目中快速搭建 AI 开发知识库。

## 包含内容

| 文件 | 目标项目中的位置 | 占位符数量 | 说明 |
|------|----------------|----------|------|
| `AGENTS.md` | `./AGENTS.md`（项目根目录） | 多 | AI 每次会话必读的开发指南，涵盖五阶段执行协议、技术栈、模块结构、代码约定和构建命令 |
| `CLAUDE.md` | `./CLAUDE.md`（项目根目录） | 无 | Claude Code 入口文件，引导 AI 读取 AGENTS.md 并列出关键文档索引 |
| `docs/README.md` | `docs/README.md` | 2 | 文档目录索引，列出 docs/ 下每个文件的用途和建议阅读顺序 |
| `docs/code-conventions.md` | `docs/code-conventions.md` | 若干 | 编码规范：统一响应格式、异常处理、Entity/DTO 约定、ORM 规则、事务管理 |
| `docs/restricted-zone.md` | `docs/restricted-zone.md` | 多 | 红线清单：受保护的表、列、枚举、架构约束和 API 契约，任何变更均需审批 |
| `docs/ci-gate-rules.md` | `docs/ci-gate-rules.md` | 3 | 变更风险自动分级（LOW/MEDIUM/HIGH）及审批流程，定义 AI 提交追溯元数据格式 |
| `docs/spec-template.md` | `docs/spec-template.md` | 4 | 功能变更规格说明书模板，涵盖边界条件、接口变更、影响范围和验收标准 |
| `docs/adr/README.md` | `docs/adr/README.md` | 2 | 架构决策记录（ADR）索引，汇总所有已记录的技术决策及其背景 |
| `docs/environment-variables.md` | `docs/environment-variables.md` | 3 | 环境变量参考：名称、用途、默认值、是否必填，可从 application.yml 自动生成 |
| `docs/api-reference.md` | `docs/api-reference.md` | 6 | 接口参考手册：路径、方法、请求/响应示例，可从 Controller 源码自动生成 |
| `docs/database-schema.md` | `docs/database-schema.md` | 5 | 数据库结构文档：表、字段、索引、约束说明，可从 DDL 或 Entity 自动生成 |
| `VARIABLES.md` | （仅供参考，不要复制到目标项目） | — | 占位符参考手册：每个变量的来源、提取方式和示例，仅在初始化时使用 |

## 使用方式

### 方式 A：AI 驱动初始化（推荐）

1. 将整个目录复制到目标项目中（或从此处引用）。
2. 在 AI 编码工具中打开目标项目。
3. 将 Bootstrap Prompt 发送给 AI（见下方）。
4. AI 会扫描项目、提取变量、渲染模板，并将文件写入正确的位置。
5. 审查生成的文档，补充 `TODO: project-specific` 标记处的内容。

### 方式 B：手动操作

1. 将每个模板文件复制到目标位置（见上表）。
2. 打开 `VARIABLES.md`，从目标项目中逐一提取变量值。
3. 替换复制文件中所有 `{{PLACEHOLDER}}` 占位符。
4. 补充 `TODO: project-specific` 标记处的内容。

## Bootstrap Prompt

参见 [bootstrap-prompt.md](bootstrap-prompt.md)，包含完整版（含精简备用版）及渲染后验证脚本。

## 生成后验证清单

- [ ] `grep -r '{{' .` 无结果（无残留占位符）
- [ ] AGENTS.md 中 Source file map 的每个文件路径均存在
- [ ] restricted-zone.md 中的表名与 Entity 表名一致
- [ ] environment-variables.md 覆盖 yml 文件中所有 `${VAR}`
- [ ] api-reference.md 的接口数量与 Controller 方法数量一致
- [ ] 无死链（所有相对路径均可解析）
- [ ] 源文件通过 ASCII 检查
- [ ] 所有 `TODO: project-specific` 标记已在最终报告中列出

## 前端工程使用指南

模板骨架（五阶段协议、CI Gate、ADR、SPEC）与技术栈无关，只需替换后端特定内容。

### 整体思路

1. 像后端项目一样复制模板文件到目标前端工程。
2. 将 Spring Boot 相关内容（技术栈表、编码规范、红线清单）替换为前端等效内容。
3. 发送相同的 Bootstrap Prompt，AI 会从 `package.json`、`vite.config.*`、`.env*` 等文件中提取变量。

### 需要适配的文件

| 文件 | 后端内容 | 前端替换方案                                               |
|------|---------|------------------------------------------------------|
| `AGENTS.md` | Java / Spring Boot 技术栈表 | 框架（React/Vue/Angular）、构建工具（Vite/Webpack）、状态管理、UI 库 等 |
| `docs/code-conventions.md` | Entity/DTO/ORM/事务规则 | 组件规范、TypeScript 严格模式配置、状态管理规则、样式方案                   |
| `docs/restricted-zone.md` | 受保护的表、列、枚举 | 受保护的路由、公共组件接口、全局 Store 结构、`localStorage` key         |
| `docs/database-schema.md` | 数据库表/字段参考 | 删除，或改造为数据模型文档（Pinia/Zustand Store 结构）                |
| `docs/api-reference.md` | Controller 接口列表 | 前端调用的后端接口契约，或暴露的 SDK/公共方法                            |
| `docs/environment-variables.md` | `application.yml` 变量 | `.env` 文件变量（`VITE_*`、`NEXT_PUBLIC_*` 等）              |

### 前端 VARIABLES.md 应新增的变量

| 变量 | 提取来源 |
|------|---------|
| `FRAMEWORK` | `package.json` → `react` / `vue` / `angular` |
| `BUILD_TOOL` | `vite` / `webpack` / `next.js` |
| `LANG` | `TypeScript` / `JavaScript` |
| `STATE_MANAGEMENT` | `pinia` / `zustand` / `redux` |
| `UI_LIBRARY` | `ant-design-vue` / `element-plus` / `shadcn-ui` |
| `PACKAGE_MANAGER` | `pnpm` / `npm` / `yarn` |
| `ROUTES` | `src/router/` 路由定义 |
| `STORES` | `src/stores/` 或 `src/store/` |
| `COMPONENTS` | `src/components/` 公共组件 |
| `ENV_VARS` | `.env*` 文件中所有 `VITE_*` / `NEXT_PUBLIC_*` 变量 |

## 模板设计原则

1. **通用骨架，项目特定内容** — 结构（章节、表格、标题）可复用，只有单元格内容需要填写。
2. **TODO 标记优于猜测** — 当 AI 无法推断某个值时，保留 `TODO: confirm with user`，而不是凭空捏造。
3. **HTML 注释提供指引** — 每个模板底部都有 `TEMPLATE NOTES` 注释块，说明需要替换什么以及如何替换。
4. **VARIABLES.md 作为唯一真实来源** — 每个占位符都有文档说明其来源、提取方式和示例。
5. **code-conventions 第 1-8 节为通用 Spring Boot 规范** — 适用于任何 Spring Boot 项目，第 9 节起为领域特定，可按需删除。
