# 内置 Skills

本目录收集适用于本仓库（Python 标准库脚本 + unittest + GitHub Actions + Markdown 文档）的通用工程技能。
按 [Agent Skills](https://agentskills.io/) 规范组织：每个子目录一个技能，入口为 `SKILL.md`。

仓库根目录的 `.github/skills` 是指向 `../.agents/skills` 的符号链接，技能本体只有这一份。

## 使用方式

- 支持 `.agents/skills/` 的客户端会自动发现这里的技能。
- 只扫描 `.github/skills/` 的客户端通过符号链接读取同一份文件。
- 技能内容为上游原文；除非同步上游更新，不要直接修改。
- 与本仓库 `AGENTS.md` 冲突时，以 `AGENTS.md` 中的仓库规则为准。

## 技能清单

### 日常开发流程（来自 AgentSkills）

| Skill | 用途 |
|---|---|
| `context-engineering` | 项目上下文、规则文件与外部数据信任边界 |
| `incremental-implementation` | 多文件改动拆成可验证的小步 |
| `test-driven-development` | 失败测试先行，修复 bug 先写复现测试 |
| `debugging-and-error-recovery` | 复现、定位、根因修复与回归保护 |
| `code-review-and-quality` | 正确性、可读性、架构、安全、性能五维审查 |
| `code-simplification` | 不改行为的前提下降低复杂度 |
| `documentation-and-adrs` | 文档同步、ADR 与文档漂移检测 |
| `ci-cd-and-automation` | GitHub Actions 与质量门禁 |
| `security-and-hardening` | 不可信输入、密钥、依赖与文件操作安全 |
| `git-workflow-and-versioning` | 原子提交、分支与版本管理 |

### 收尾与验证（来自 Superpowers）

| Skill | 用途 |
|---|---|
| `verification-before-completion` | 宣称完成前先运行验证并读取输出 |

### 小步、克制与验证（来自 Caveman）

| Skill | 用途 |
|---|---|
| `investigate-first` | 原因不明时先取证、排序假设再修改 |
| `lean-build` | 新功能严格限定范围，避免过度设计 |
| `surgical-patch` | 在最小责任层修复 bug，保留周边行为 |
| `safe-refactor` | 验证包围结构改动，保持行为不变 |
| `verify-and-stop` | 只做验收证明，不顺势扩 scope |
| `caveman-commit` | 简洁的 Conventional Commits 提交信息 |

### 最小改动与审计（来自 Ponytail）

| Skill | 用途 |
|---|---|
| `ponytail` | 最小完整改动，优先复用现有代码与标准库 |
| `ponytail-review` | 面向变更的质量审查 |
| `ponytail-audit` | 整仓 bug、安全、测试、性能与冗余审计 |
| `ponytail-debt` | 汇总 `shortcut:` 标记的延后事项 |

### 为 Agent 写作（来自 SkillsForRealEngineers）

| Skill | 用途 |
|---|---|
| `writing-for-agents` | 编写或修改 `AGENTS.md`、`CLAUDE.md` 与技能文档 |

### 测试价值（来自 Archify）

| Skill | 用途 |
|---|---|
| `test-value` | 判断测试是否保护了值得保护的边界，控制测试成本 |

## 来源与许可

| 来源项目 | 链接 | 许可 | 许可文件 |
|---|---|---|---|
| AgentSkills | https://github.com/addyosmani/agent-skills | MIT | `_licenses/AgentSkills-MIT.txt` |
| Superpowers | https://github.com/obra/superpowers | MIT | `_licenses/Superpowers-MIT.txt` |
| Caveman | https://github.com/JuliusBrussee/caveman | Apache-2.0（部分 MIT） | `_licenses/Caveman-Apache-2.0.txt`、`_licenses/Caveman-MIT.txt` |
| Ponytail | https://github.com/DietrichGebert/ponytail | MIT | `_licenses/Ponytail-MIT.txt` |
| SkillsForRealEngineers | https://github.com/mattpocock/skills | MIT | `_licenses/SkillsForRealEngineers-MIT.txt` |
| Archify | https://github.com/tt-a1i/archify | Apache-2.0（部分 MIT） | `_licenses/Archify-Apache-2.0.txt`、`_licenses/Archify-MIT.txt` |

`test-value` 自带一份上游 `LICENSE`，保留不动。

## 同步方式

从上游复制整个技能目录（包含 `references/`、`scripts/`、`agents/` 等附属文件），保持目录名与
`SKILL.md` frontmatter 中的 `name` 一致。不要只复制 `SKILL.md`，否则相对引用会失效。
