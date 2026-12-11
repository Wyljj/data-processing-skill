# data-processing-skill

面向 AI 智能体的**数据整理与可视化**技能包，遵循 Agent Skills 规范（`SKILL.md` + 参考文档 + 脚本）。

把它放进任何支持 Skills 的智能体（Claude Code、Trae、Codex CLI、Gemini CLI、Cline 等）的技能目录后，该智能体即可在处理 CSV / Excel / JSON 时自动启用数据探索、清洗、转换、合并与图表生成能力。

## 能力边界

**做**：数据探索、数据清洗、格式转换、多表合并、数据透视、可视化图表、看板搭建

**不做**：业务结论生成、归因分析、预测建模、报告撰写、数据采集/爬虫、数据库连接、统计假设检验

> 需要经营分析、归因或报告产出时，应搭配专门的业务分析技能，本技能只负责把数据整理干净并按需出图。

## 目录结构

```
data-processing/
├─ SKILL.md                      # 技能主体：约束、三条工作流、环境检测
├─ references/
│  ├─ data-recipes.md            # pandas 常用代码模式（读取/清洗/合并/透视）
│  ├─ chart-selection.md         # 图表类型选择决策树
│  ├─ quality-checklist.md       # 数据质量六维评估标准
│  └─ output-standards.md        # 输出文件编码与命名规范
└─ scripts/
   └─ chart_render.py            # ECharts 渲染引擎（单图 / 仪表板，仅用标准库）
```

`SKILL.md` 内所有 `references/*`、`scripts/*` 均为相对路径引用，安装时请保持目录结构完整。

## 安装

### 方式一：直接克隆（推荐，便于后续更新）

```bash
# 选一个你的智能体实际加载的 skills 根目录
git clone https://github.com/Wyljj/data-processing-skill.git _tmp_skill
mkdir -p ~/.claude/skills                       # Claude Code 个人级
cp -r _tmp_skill/data-processing ~/.claude/skills/data-processing
rm -rf _tmp_skill
```

常见 skills 根目录：

| 智能体 | 个人级路径 | 项目级路径 |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `<项目根>/.claude/skills/` |
| Trae | `~/.trae-cn/skills/` | — |
| 通用约定 | — | `<项目根>/.agent/skills/` |

### 方式二：目录链接（跟随上游同步，Windows）

```powershell
New-Item -ItemType Junction `
  -Path "$env:USERPROFILE\.claude\skills\data-processing" `
  -Target "<本仓库路径>\data-processing"
```

跨盘或权限受限时，Junction 会失败，改用 `Copy-Item -Recurse` 复制。

### 方式三：不支持 Skills 的智能体

把 `SKILL.md` 正文并入规则文件（`.cursor/rules/*.mdc`、`AGENTS.md`、`CLAUDE.md`），保留「核心约束 + 三条工作流 + 环境依赖」三节，删去装饰性说明；`references/` 与 `scripts/` 放到固定目录后以绝对路径按需读取。规则文件中**必须保留 `description` 的触发条件原文**，否则不会被自动唤起。

## 依赖

| 依赖 | 用途 | 是否必需 |
|---|---|---|
| Python 3 | 执行处理脚本 | 必需 |
| `pandas`、`openpyxl`、`chardet` | Excel/CSV 读取与中文编码检测 | 处理数据时必需 |
| 无 | `chart_render.py` 仅用标准库 | — |

```bash
pip install pandas openpyxl chardet
```

Windows 若提示找不到 `python`，可改用 `py` 或 `python3` 启动器。

## 触发方式

无需显式点名技能，以下表述会自动唤起：

- "帮我看看这份数据有什么问题"
- "清洗一下这个 Excel"
- "把这两个表合并"
- "用这份数据做个图表 / 做个看板"
- 直接附上数据文件并说"分析一下"

## 验证安装

新开会话，不提技能名字，直接给一份数据文件并说：

> 帮我看看这份数据的质量，有问题就说清楚怎么处理。

正确响应应包含：数据概况（行数/列数/字段类型）→ 质量问题分级（阻断性 / 需决策 / 轻微）→ 处理方案。完全没有反应即说明 `SKILL.md` 的 frontmatter 未被索引，检查 skills 根目录是否为当前会话实际加载的路径。

## 更新

方式一安装的，重新执行克隆覆盖即可；需要保留历史时改为把仓库本身克隆到 skills 根目录并重命名：

```bash
git clone https://github.com/Wyljj/data-processing-skill.git ~/.claude/skills/data-processing-repo
# 或对已有仓库更新
git -C ~/.claude/skills/data-processing pull
```

方式二用 Junction 的，上游变更即时生效，无需操作。

## 许可

上游插件标注为 `UNLICENSED`（内部资产），请在使用与分发前确认授权范围。
