---
name: spec-commit
description: 按 Conventional Commits 规范编写提交信息和 PR 标题。当你需要提交变更、撰写 commit message、合并提交或命名 PR 时使用，可提供正确的类型（feat/fix/docs/...）、范围、破坏性变更标记和祈使语气标题。
license: MIT
compatibility: opencode
metadata:
  audience: developers
  workflow: git
---

# 提交规范指南

按 Conventional Commits 格式编写提交信息和 PR 标题，使提交历史可被机器读取，支持自动生成变更日志和版本号。
规范：https://www.conventionalcommits.org

## 格式

```
<type>(<scope 可选>): <祈使语气标题>

<body 可选 — 变更内容与原因，每行约 72 字符宽度>

<footer 可选 — BREAKING CHANGE:、Closes #123、Co-authored-by:>
```

## 类型

| Type       | 用途                                               | SemVer |
| ---------- | -------------------------------------------------- | ------ |
| `feat`     | 新增面向用户的功能                                   | minor  |
| `fix`      | 修复 Bug                                           | patch  |
| `docs`     | 仅文档变更                                         | —      |
| `style`    | 格式/空格调整，无行为变化                            | —      |
| `refactor` | 既不修复 Bug 也不新增功能的代码重构                   | —      |
| `perf`     | 性能优化                                           | patch  |
| `test`     | 新增或修复测试                                      | —      |
| `build`    | 构建系统或依赖变更                                   | —      |
| `ci`       | CI 配置和脚本                                      | —      |
| `chore`    | 不涉及 src 或 test 的维护性工作                      | —      |
| `revert`   | 回退之前的提交                                       | —      |

## 规则

1. **标题使用祈使语气**：用"新增"而非"新增了"/"新增的"。
2. **标题不加句号**；尽量控制在 ~30 个汉字以内。
3. **scope 是可选的**，用于标注影响范围：`feat(解析器): ...`。
4. **破坏性变更**在 type/scope 后加 `!`，**并且/或者**在 footer 中用 `BREAKING CHANGE:` 说明迁移方式。
5. **每次提交只做一件事。** 将不相关的工作拆分提交。
6. 在 footer 中引用 issue（`Closes #42`），不要放在标题中。
7. **本项目使用中文**：标题行（subject）和正文（body）均使用中文撰写。
8. **正文使用项目符号列表**：每条变更独占一行，以 `- ` 开头。禁止将多条变更合并为一个自然段。

## 示例

多文件/多变更提交——正文必须用项目符号逐条列出：

```text
feat(auth): 新增 OAuth2 第三方登录

- 后端新增 /auth/callback 与 /auth/login 接口，支持授权码流程
- 前端新增登录页第三方按钮组件与回调处理逻辑
- 补充用户信息脱敏展示

style(dashboard): 优化图表配色并调整面板布局

- 统一图表组件在浅色和深色主题下的配色方案
- 将侧边栏宽度从 280px 缩减为 220px
- 修复数据卡片在窄屏下的溢出问题
```

微小改动可以省去正文，单行即可：

```text
fix(api): 修复序列化前对空用户的空指针防护

docs: 补充 README 中技能自动发现路径的说明

refactor(routing)!: 移除旧版路由匹配器

BREAKING CHANGE: 旧版路由匹配器已移除，调用方须改用新版路由注册 API。
```

## 何时不必过度工程化

对于微小的单文件调整，一行 `type: subject` 就够了——只有当 diff 无法直观看出**为什么**时才需要正文。如果仓库已有不同但一致的提交风格，匹配其既有习惯。
