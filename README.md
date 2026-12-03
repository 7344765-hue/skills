# skills

我的 Skill 库。**每接一个任务，开工前先查这里**：命中就直接用，没命中才按常规做法执行。

## 开工前的固定动作

1. 先看「索引」：本机自带 67 条（`builtin`）+ 本库已验证 + 外部候选池。
2. 命中 `builtin` → 直接读本机对应目录的 SKILL.md 执行，同时看「本机适配」列，跨环境的不硬试。
3. 命中 `verified` → 读本库该条目下的 SKILL.md，严格按步骤走。
4. 只命中 `candidate` → 可以试，但本次收尾必须回填「是否真的跑通」。
5. 什么都没命中 → 常规流程做完；做法值得复用的，收尾补一条 `candidate`。
6. 本次实际跑通的 → `candidate` 升 `verified`，踩的坑写进该条目的「注意事项」。

## 状态定义

| 状态 | 含义 |
| --- | --- |
| `builtin` | 本机自带、随环境加载，开箱可用；可用性由平台保证，不需我再验证。**但绑定环境**，跨系统、跨端、需登录的按「适配」列判 |
| `verified` | 在本机实实在在跑通过至少一次，步骤、依赖、坑都记全了 |
| `candidate` | 来源可信（官方仓库 / 高星仓库），但**还没在本机验证** |
| `rejected` | 试过，跑不通或不适用，写明原因，避免下次再踩 |

> 外部来的只认 `verified`。「高星」不等于「能用」——跨 agent 生态的 Skill 常依赖它自己的运行时、插件或模型，照搬过来会缺件。

## 目录约定

```
README.md               索引 + 规则
CONVENTIONS.md          什么算「跑通过」
builtin/CATALOG.md      本机自带 67 条能力总表（按 7 类）
verified/<name>/        已跑通，含 SKILL.md（本库自持，可直接用）
candidates/<name>/      待验证，含 source.md（原始仓库路径）+ 试用记录
```

## 索引

### 一、本机自带（67 条）

全表在 **[builtin/CATALOG.md](builtin/CATALOG.md)**，分 7 类：

| 类别 | 数量 | 覆盖 |
| --- | --- | --- |
| 办公文档与表格 | 5 | Word、PDF、PPT、Sheet、演示局部修改 |
| 飞书协同 | 18 | 文档、云盘、多维表、知识库、IM、邮件、日历、会议、待办、审批、OKR、通讯录 |
| 电商与本地生活 | 9 | 商品检索、搭配、预约提单、售后、本地生活履约、地点推荐、打车、礼品卡 |
| 视觉与视频 | 13 | 生图改图、视频生成、UI 设计、视觉企划、即梦、剪映、Seedance、审美审查 |
| 媒体处理 | 3 | 抠图、OCR、字幕、超清、转码、公钥、暗水印 |
| 浏览器与桌面 | 6 | 网页自动化、桌面 GUI 操控（分 VM / macOS / Windows 三套） |
| 工具杂项 | 13 | 定时任务、录音、同传、地图、行程、企业搜索、HTML、Skill 编写、小红书 |

### 二、本库已验证

| Skill | 适用任务 | 验证日期 |
| --- | --- | --- |
| _暂无_ | | |

### 三、外部候选池

| 来源 | 星数 | 内容 | 状态 |
| --- | --- | --- | --- |
| [anthropics/skills](https://github.com/anthropics/skills) | 203.9k | 官方 Agent Skills 集合，覆盖最广、结构最规范（19 条子技能清单见 `candidates/anthropics-skills/source.md`） | candidate |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 338.3k | 工程向 Skills，取自作者自己的 .agents 目录 | candidate |
| [obra/superpowers](https://github.com/obra/superpowers) | 331.9k | 技能框架 + 软件开发方法论，含 subagent 编排 | candidate |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 157.9k | UI/UX 设计智能，前端页面、落地页 | candidate |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 315.6k | agent harness 优化：技能、记忆、安全、研究优先开发 | candidate |
| [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) | 172.9k | 成建制的「AI 公司」角色包 | candidate |

## 新增一条

- 外部来的：拷进 `candidates/<name>/`，写 `source.md`（原仓库 / 原路径 / 提交号），SKILL.md 尽量原样保留。
- 自己做的：直接进 `verified/<name>/`，按 `verified/_TEMPLATE/SKILL.md` 起头。
- 每条都要在索引表里落一行，否则下次找不到等于没有。

## 验证记录

| 日期 | Skill | 任务 | 结果 | 备注 |
| --- | --- | --- | --- | --- |
| 2026-12-03 | — | 建库 | 完成 | 67 条 builtin 入目录，外部候选池 6 个来源 |
