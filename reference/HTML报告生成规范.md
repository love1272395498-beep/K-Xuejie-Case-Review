# Case 复盘 HTML 报告生成规范

本文件只在 Phase 12、且学员明确选择“生成 HTML 报告”后读取。目标是把本轮已经完成的复盘内容整理成一份可离线打开、方便长期保存与打印的单文件报告。

## 1. 内容边界

- 必须收录 Phase 4-9 的完整复盘正文，不压缩、不改写结论、不遗漏证据。
- 已生成 Phase 11 商业认知速览时，必须一并收录；未生成时，删除母版中的速览导航项和整个速览 section。
- 把 Phase 9.5 的“今天一句话带走”放进封面 takeaway 区。
- 作者只在页脚保留一句：“本报告由 K 学姐研发的 KS-case-review 生成。”
- 不写产品、价格、课程、主页、搜索引导或任何销售推荐。

## 2. 使用母版

复制 `assets/case-review-report-template.html` 到目标路径，再替换全部 `{{...}}` 占位符。不要从空白文件重写 CSS，也不要修改既定色板、字体分工、刊头、K 印章和版式骨架。

占位符映射：

| 占位符 | 填入内容 |
|---|---|
| `{{LANG}}` | `zh-CN` 或报告对应语言代码 |
| `{{DOCUMENT_TITLE}}` | `{Case 主题}｜Case 复盘报告` |
| `{{CASE_TYPE}}` | 识别出的 Case 类型 |
| `{{CASE_TOPIC}}` | 一句话 Case 主题 |
| `{{CANDIDATE}}` | 面试者代号；没有就写“面试者” |
| `{{GENERATED_DATE}}` | 本地日期，格式 `YYYY-MM-DD` |
| `{{TOTAL_SCORE}}` | 六维总分，如 `36 / 60` |
| `{{TOTAL_STATUS}}` | 对总分的简短级别说明，不新增诊断 |
| `{{TAKEAWAY}}` | Phase 9.5 的收获金句 |
| `{{SCORE_ROWS}}` | 六个维度的表格行 |
| `{{DIMENSION_DETAILS}}` | 六个维度的完整判断、证据、改进和观点清单 |
| `{{FRAMEWORK_DIAGNOSIS}}` | 框架质量分数、四项判断和对比漏点 |
| `{{MISSING_POINTS}}` | Case 拆解关键漏点 |
| `{{ONE_LINE_SUMMARY}}` | Phase 7 的犀利总结 |
| `{{MAJOR_ISSUES}}` | 2-4 个重大问题、证据和后果 |
| `{{IMPROVEMENT_PLAN}}` | 重点方向、具体举动和马上能改善的点 |
| `{{BUSINESS_OVERVIEW}}` | 完整商业认知速览；没有则删除对应导航和 section |

## 3. HTML 转换规则

- 只做 Markdown → 语义 HTML 的格式转换，不重写内容。
- 标题使用 `h2/h3/h4`；段落使用 `p`；清单使用 `ol/ul`；原话和一句话总结使用 `blockquote`。
- 表格外包一层 `<div class="table-scroll">`，避免手机横向溢出。
- 六维表格每行按分数加 class：8 分及以上 `status-good`，5-7 分 `status-watch`，4 分及以下 `status-risk`。
- 每个维度详情包在 `<article class="diagnostic-block">` 中；证据逐条列出，不合并成一个长段落。
- 重大问题包在 `<article class="issue-block">` 中；具体动作可使用 `<p class="action-line">`。
- 商业认知速览不能只做通用 Markdown 转换，必须使用母版提供的速览组件：
  - 每个一级框架板块使用 `<section class="overview-part">`，标题使用 `h4`，并明确写 `Part 1 / Part 2 / Part 3`。
  - 每个框架子点使用 `<article class="overview-point">`；子点内建立 `<div class="overview-point-grid">`，把“本题已给”和“该补 · brainstorm”分别放进 `<div class="overview-evidence">` 与 `<div class="overview-brainstorm">`，不得合并成一个段落。
  - 两个栏目的标签使用 `<strong class="overview-label">本题已给</strong>` 与 `<strong class="overview-label">该补 · brainstorm</strong>`。
  - 风险与下一步整块使用 `<aside class="overview-risk">`，每条先加粗风险类别或动作名称。
  - 精炼结论必须使用 `<aside class="overview-conclusion">`，内部放 2-4 个 bullet；每条先写加粗标签。不要把精炼结论输出成普通段落。
- 速览其余部分也以短段落、bullet 和卡片为主；同一段尽量不超过 4 行，避免形成连续文本墙。
- 对所有来自文稿的 `<`、`>`、`&` 做 HTML 转义，避免原话破坏页面结构。
- 如果报告语言不是中文，把母版中的可见固定标签一并翻译成报告语言；CSS class 和占位符名称不翻译。

## 4. 文件路径

- 已保存 Markdown 时：HTML 与 Markdown 放在同一目录，使用同名 stem，例如 `零售并购_20260716.html`。
- 未保存 Markdown 时：默认写入 `{当前工作目录}/Case复盘/{Case名}_{YYYYMMDD}.html`。
- 文件名去除 `<>:"/\\|?*` 等非法字符，连续空格改为单个短横线。
- 必须返回绝对路径；不要只给相对路径。

## 5. 打开与交付

1. 以 UTF-8 写入单个 `.html` 文件，不引用 CDN、在线字体、远程图片或旁路 CSS。
2. 环境支持桌面打开时，生成后直接用系统默认浏览器打开：Windows 用 `Start-Process -FilePath <绝对路径>`，macOS 用 `open <绝对路径>`，Linux 用 `xdg-open <绝对路径>`。
3. 如果处于无桌面的远程或沙箱环境，不强行打开；返回可点击的绝对文件路径。
4. 告诉学员页面右上角“打印 / 存为 PDF”可用于长期归档。

## 6. 生成后检查

- 搜索 `{{`：结果必须为 0，不能残留任何占位符。
- 确认文件含 `<!doctype html>`、`<meta charset="utf-8">` 和闭合的 `</html>`。
- 确认六维总表恰好 6 行，六个维度详情齐全，Phase 4-9 六大块全部存在。
- 已生成速览时确认速览正文和导航都存在；未生成时确认两者都不存在。
- 实际在浏览器打开一次，至少检查桌面宽度与手机窄屏：无横向溢出、表格可滚动、正文清楚、打印按钮可用；手机端“本题已给 / 该补 · brainstorm”必须从双栏自动变成单栏。
- 已生成速览时，确认 `overview-part`、`overview-evidence`、`overview-brainstorm`、`overview-risk`、`overview-conclusion` 五类组件都至少出现一次。
- 打印预览中隐藏工具栏和目录，正文不被裁切；颜色仍有清楚对比。
