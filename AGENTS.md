# AGENTS.md

本文件为在本仓库工作的 AI coding agent 提供项目级规则。使用说明见
[README.md](README.md)，分析文档模板见 [analysis/TEMPLATE.md](analysis/TEMPLATE.md)。

## 仓库定位

每周抓取 GitHub Trending（weekly），生成中文 Markdown 周报：

- `fetch_trending.py`：抓取、解析、格式化、发布周报，**纯 Python 标准库，零外部依赖**
- `test_fetch_trending.py`：标准库 `unittest` 测试，禁止依赖真实网络
- `weekly/`：脚本自动生成的周报
- `analysis/`：可选的人工/AI 周报分析，文件名与周报一致
- `.github/workflows/trending.yml`：每周一北京时间 00:00 自动运行并提交周报

## 修改前先读

按任务读取最小必要文件：

- 通用改动：`fetch_trending.py`、`test_fetch_trending.py`、`README.md`
- 定时任务/发布时间：`.github/workflows/trending.yml`
- 分析文档：对应 `weekly/YYYYMMDD-YYYYMMDD.md` 和 `analysis/TEMPLATE.md`

## 常用命令

```bash
# 完整测试（必须通过）
python3 -m unittest -v

# 语法检查
python3 -m py_compile fetch_trending.py

# 在线抓取（会产生真实周报和 README 改动，非必要不运行）
python3 fetch_trending.py

# 从本地 HTML 调试解析（不联网）
python3 fetch_trending.py sample.html
```

## 内置 Skills

通用工程技能位于 `.agents/skills/`（`.github/skills` 是指向它的符号链接，技能本体只有一份）。
开始任务时先查看可用技能的 `SKILL.md`，命中任务类型时按对应技能流程执行；
来源、许可与筛选说明见 `.agents/skills/README.md`。技能内容为上游原文，除同步上游更新外不要改写。

CI 使用 Python 3.12，工作流按 UTC 周日 16:00 运行（北京时间周一 00:00）。

## 模块职责

- `TrendingParser`：从 HTML 卡片解析仓库；仓库链接优先取 `<h2>` 内链接，
  忽略 `sponsors`、`orgs`、`topics` 等保留路径；非 `<h2>` 布局使用回退逻辑。
- `format_number` / `truncate_description`：数字缩写与简介截断。
- `generate_report`：生成完整 Markdown 周报，按本周增星降序排列。
- `update_latest_report`：只替换 README 中
  `<!-- LATEST_REPORT_START -->` 与 `<!-- LATEST_REPORT_END -->` 之间的内容。
- `atomic_write` / `publish_report`：原子写入，README 更新失败时回滚周报。
- `report_week`：按 `Asia/Shanghai` 返回最近一个已结束周日所在的周一至周日。

## 不可破坏的不变量

### 依赖与运行

- `fetch_trending.py` 必须保持纯标准库；不要引入 `requests`、BeautifulSoup 等依赖。
- 测试不得访问外网，使用内联 HTML 或临时文件。
- 抓取失败或解析到 0 个仓库时不得写入空周报，应抛出异常并失败退出。
- 不要削弱原子写入、README 更新失败回滚、抓取重试等已有保护。

### 解析

- `/sponsors/OWNER` 不是仓库链接；即使它出现在真实仓库链接之前也必须忽略。
- 保留 GitHub 站点级保留路径过滤，不要放宽为任意两段路径。
- 修改解析逻辑时补充回归测试，覆盖：Sponsor 链接顺序、保留路径、
  `<h2>` 优先与回退、star/fork 链接带 query 参数等情况。

### 周次与发布时间

- 周报周期按北京时间计算，取最近一个已结束的周日所在周（周一至周日）。
- 周一 00:00 运行应生成上一周；周中手动运行也回退到最近一个完整周。
- 日期改动必须保留/增加周一、周日、周中执行的测试。
- 文件名必须是 `YYYYMMDD-YYYYMMDD.md`，开始日为周一、结束日为周日。
- 不要擅自修改工作流 cron；当前 `0 16 * * 0` 对应北京时间周一 00:00。

### 周报格式

- 标题、统计周期、总数说明、排行榜表格、项目链接速查和生成时间页脚保持完整。
- 条目按 `stars_week` 降序排列；表格与速查列表顺序一致。
- 数字统一经 `format_number`；简介截断分别使用 100/80 字符并带 `...`；
  空语言/空简介显示 `—`；表格中的 `|` 必须转义。
- 页脚日期使用北京时间当天，除非测试显式传入 `generated_on`。

### weekly/ 与 README

- `weekly/` 是自动抓取产物，正常情况下由脚本生成，不应手工改动。
- 经确认的历史数据错误（如旧解析器产生的 `sponsors/OWNER` 链接、错误周次文件名）
  可以统一修正，但必须同步更新对应 `analysis/` 文档，并保持排名、星数、简介和日期语义不变。
- `README.md` 中 LATEST_REPORT 标记必须保持唯一且顺序正确；该区块由脚本维护。
- README 的其他说明可以手动更新，但描述必须与当前行为一致。

### analysis/

- `analysis/` 文档与 `weekly/` 同名对应，属于可选补充，不要求每期都有。
- 基于同名周报撰写，参考 `TEMPLATE.md` 的结构和既有风格。
- 排名、增星数必须来自原周报；合计与占比是近似值时明确说明。
- 周报条目应指向真实仓库；不要保留 `sponsors/OWNER` 作为项目链接或在正文中继续讨论 Sponsor 页面口径。
- 不确定的项目定位或仓库映射需核实并说明依据；不要编造数据或功能。
- 更新覆盖范围等说明时，以实际文件为准。

## 修改流程

1. 先读相关源码与测试，确认改动边界。
2. 做最小完整改动，不顺便重构无关代码。
3. 行为变化先补/改测试，再实现。
4. 运行 `python3 -m unittest -v` 和 `python3 -m py_compile fetch_trending.py`。
5. 检查 `git diff`，确认没有改动 `__pycache__`、临时 HTML 或无关文件。
6. 提交信息沿用 Conventional Commits（如 `fix:`、`docs:`）；
   周报自动提交为 `📊 add weekly trending report YYYYMMDD`。

## 不要做

- 不要在没有核对的情况下批量改写历史 `weekly/*.md`；修复需同步 `analysis/` 并保持排名与统计数据不变。
- 不要添加第三方依赖或联网测试。
- 不要把临时文件、抓取 HTML、缓存或密钥提交进仓库。
- 不要伪造测试结果；无法运行测试时明确说明原因。
- 不要在未要求时改变周报调度时间、输出目录或文件命名规则。

## 本文件维护

保持本文件简短、可执行、项目特定。详细说明链接到 README 或
`analysis/TEMPLATE.md`，不要重复粘贴。若未来新增子模块需要独立规则，
可添加子目录 `AGENTS.md`，但整个链路上的 AGENTS.md 总量应远低于
Codex 默认 32 KiB 预算。
