# anthropics/skills 候选清单

- 原仓库：https://github.com/anthropics/skills
- 拉取时间：2026-12-03（当时星数 203.9k，main 分支）
- 状态：**candidate**，尚未在本机逐条验证

## 子技能清单（路径 `skills/<name>/`）

| Skill | 干什么用 | 与本机内置是否重叠 |
| --- | --- | --- |
| `docx` | Word 文档读写、按模板排版 | 与内置 word 重叠，需对比 |
| `pdf` | PDF 读取、表单填写、拆合页、扫描件解析 | 与内置 pdf 重叠，需对比 |
| `pptx` | 演示文稿创建与编辑 | 与内置 ppt 重叠，需对比 |
| `xlsx` | Excel 公式、数据清洗、财务建模 | 与内置 sheet 重叠，需对比 |
| `doc-coauthoring` | 文档分段、多轮协作起草 | 无，值得优先验 |
| `canvas-design` | 画布式视觉构图与排版 | 部分重叠 |
| `frontend-design` | 前端页面视觉设计 | 与内置 html / doubao-ui-design 重叠 |
| `brand-guidelines` | 品牌规范落地到输出物 | 无，可验 |
| `theme-factory` | 批量衍生配色 / 主题 | 无 |
| `web-artifacts-builder` | 可交互网页工件 | 与 html 重叠 |
| `webapp-testing` | 网页自动化测试与录制 | 无，依赖浏览器环境 |
| `mcp-builder` | 从零写 MCP server | 无 |
| `skill-creator` | 写新 Skill 的方法论 | 与内置 skill-creator-for-work 重叠 |
| `algorithmic-art` | 生成式艺术 / 算法图形 | 无 |
| `slack-gif-creator` | 生成 slack 尺寸动图 | 不适用（本机无需） |
| `internal-comms` | 内部通知 / 公告文案 | 无 |
| `academy-guide` | 教程式长文编排 | 无 |
| `claude-api` | Claude API 用法 | 不适用 |
| `discernment-nudge` | 判断力提醒小钩子 | 不适用 |

## 验证优先级（我的建议）

1. `docx` / `pdf` / `pptx` / `xlsx` —— 与内置同类，直接拿来比对，看谁的产出更硬。
2. `doc-coauthoring`、`brand-guidelines`、`theme-factory` —— 内置没有，价值高。
3. 其余按任务需要单条拉取。

## 试用记录

| 日期 | Skill | 任务 | 结果 | 备注 |
| --- | --- | --- | --- | --- |
| — | — | — | — | 尚无 |
