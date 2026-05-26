# VibeDocs

VibeDocs 是一套面向 Claude Code 协作的文档治理工作流模板，核心目标是把项目文档按“空间轴”和“时间轴”拆开维护，避免文档散乱、进展不可追踪、方案和复盘互相脱节。

## 核心理念

本项目采用“**双轴解耦、时空联动**”的文档管理方式：

- **空间轴：`DOCS_MAP.md`**  
  按技术层级、模块、主题分类索引根目录治理文档与 `docs/` 下的长期/短期文档。

- **时间轴：`PROGRESS.md`**  
  按日期和里程碑记录开发进展、关键决策、踩坑复盘与验证结果。

两者互相链接：`DOCS_MAP.md` 负责回答“文档在哪里、属于什么主题”，`PROGRESS.md` 负责回答“什么时候做了什么、为什么、结果如何”。

## 适用场景

VibeDocs 适合用于：

- 希望 Claude Code 在开发过程中自动维护项目文档的代码仓库。
- 需要长期沉淀架构设计、技术方案、调研结论和问题复盘的项目。
- 多轮 AI 协作中容易遗失上下文、缺少进度追踪的项目。
- 需要把文档治理规范迁移到多个项目中的团队或个人。

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `CLAUDE.md` | Claude Code 的常驻项目指令，定义文档治理、归档、进度记录和豁免规则。 |
| `skills/dual-axis-documentation-governance/SKILL.md` | 可复用的双轴文档治理 skill，适合长期个人或团队环境安装使用。 |
| `templates/claude-addon-skill.md` | 极短 `CLAUDE.md` 触发器，适合已安装 skill 的项目追加使用。 |
| `templates/claude-addon-full.md` | 无 skill 依赖的完整 fallback 追加块，适合复制即用。 |
| `DOCS_MAP.md.example` | 文档空间轴索引示例，可复制为 `DOCS_MAP.md` 使用。 |
| `PROGRESS.md.example` | 项目时间轴记录示例，可复制为 `PROGRESS.md` 使用。 |
| `README.md` | 项目说明与使用入口。 |

## 推荐目录结构

当项目产生需要长期保留的文档时，推荐使用以下结构：

```text
.
├── CLAUDE.md
├── DOCS_MAP.md
├── PROGRESS.md
├── README.md
└── docs/
    ├── architecture/   # 架构设计、系统边界、核心技术决策
    ├── features/       # 业务功能方案、交互流程、模块说明
    ├── research/       # 技术调研、方案对比、选型依据
    ├── ops/            # 部署、运维、环境变量、配置说明
    ├── testing/        # 测试策略、质量保障、验证方案
    └── postmortems/    # 问题复盘、严重 Bug 分析、踩坑记录
```

## 使用方式

### 1. 选择接入方式

推荐两种方式：

- **Skill 方式**：将 `skills/dual-axis-documentation-governance/` 安装到 Claude Code 的 skills 目录，然后把 `templates/claude-addon-skill.md` 追加到目标项目的 `CLAUDE.md` 末尾。
- **复制即用方式**：如果不方便安装 skill，直接把 `templates/claude-addon-full.md` 追加到目标项目的 `CLAUDE.md` 末尾。

如果目标项目还没有 `CLAUDE.md`，可以先创建一个基础文件，再追加上述模板。

### 2. 初始化双轴文件

在目标项目根目录创建：

- `DOCS_MAP.md`：可从 `DOCS_MAP.md.example` 复制。
- `PROGRESS.md`：可从 `PROGRESS.md.example` 复制。

如果使用 Claude Code 执行文档归档、方案沉淀、重大进展记录或复盘记录，`CLAUDE.md` 中的规则会要求 Claude 在缺失时自动创建这些基础文件。

### 3. 开始按规则协作

后续让 Claude Code 执行开发、设计、调研或复盘任务时，它应按以下原则维护文档：

1. 方案文档优先放入 `docs/` 对应分类目录。
2. 新增 `docs/` 文档后同步更新 `DOCS_MAP.md`。
3. 完成重大迭代、重构、严重 Bug 修复或关键工程变更后更新 `PROGRESS.md`。
4. 小改动、格式化、文案微调等低风险变更不写流水账。

## 文档命名规范

推荐使用稳定、简短、可搜索的英文小写文件名：

- `YYYY-MM-DD-topic.md`
- `topic-purpose.md`

示例：

- `2026-05-26-auth-redesign.md`
- `api-cache-strategy.md`
- `checkout-bug-postmortem.md`

避免使用含义模糊的名称，例如：

- `new-doc.md`
- `方案1.md`
- `临时.md`

## 维护原则

- `DOCS_MAP.md` 只做分类索引，不写长篇复盘。
- `PROGRESS.md` 只做时间线摘要，不替代详细设计文档。
- 详细设计、调研、复盘应放入 `docs/` 下，再由双轴文件链接。
- 旧方案被替代时，不静默覆盖历史结论，应标注“已废弃”或“被替代”。
- 文档更新应服务于后续理解、决策复现和里程碑追踪，避免形式化流水账。

## 当前状态

当前仓库提供的是通用文档治理工作流模板，尚未绑定具体技术栈、构建命令或测试命令。将其迁移到实际项目后，应结合目标项目补充对应的运行、测试和部署说明。
