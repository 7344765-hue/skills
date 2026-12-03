# 本机自带能力目录（67 条）

> 这部分不是外部拉来的，是当前环境安装在我身上的 Skill。状态记为 `builtin`：随环境加载、开箱可用，不需要我再「验证一遍能不能跑」；但它们与环境、账号、客户端形式强绑定，适配列写清了哪些在当前环境用不了。

- 采集时间：2026-12-03
- 采集方式：扫描本机 `.skills`（61 条）与 `.user_skills`（6 条）的 SKILL.md，取名字与描述摘要
- 注意：下表是**摘要**，不是原文。真正执行时要读对应目录下的 SKILL.md，以原文为准
- 类别：办公文档、飞书协同、电商与本地生活、视觉与视频、媒体处理、浏览器与桌面、工具杂项

## 1. 办公文档与表格（5）

| Skill | 能干什么 | 触发 | 本机适配 |
| --- | --- | --- | --- |
| `word` | Word 读写、正式文书与专业排版（公文、合同、专利司法） | .docx / Word / 需排版的文书 | ✔ 可用（不处理飞书在线文档、PDF） |
| `pdf` | PDF 读取、创建、编辑、转换、拆合页、表单填写、扫描件解析 | 提供或要求生成 PDF | ✔ 可用 |
| `ppt` | 飞书幻灯片创建、改页、读页 | 演示文稿 / 幻灯片 | ✔ 可用（本地 .pptx 走 python 或 ppt-master） |
| `sheet` | Excel/CSV 与在线表格：读写、分析、建模、可视化 | 附件、表格链接/token、任何表格操作 | ✔ 可用 |
| `presentation-change-control` | 既有 PPT 局部增删改、保页序保数据 | 已有演示需要改而不是重做 | ✔ 可用 |

## 2. 飞书协同（18）

| Skill | 能干什么 | 本机适配 |
| --- | --- | --- |
| `lark-doc` | 飞书/豆包在线文档读写、思维笔记 | ✔ 需登录态 |
| `lark-drive` | 云空间文件管理、导入为 docx/sheet/base、搜索、密级标签 | ✔ |
| `lark-base` | 多维表格：台账/进度/项目/订单，多视图、仪表盘、自动化 | ✔ |
| `lark-wiki` | 知识库空间与节点管理 | ✔ |
| `lark-markdown` | 飞书原生 Markdown 文件读写与版本对比 | ✔ |
| `lark-whiteboard` | 画板导出图片 / 节点结构、内容更新 | ✔ |
| `lark-im` | 收发消息、群管理、搜聊天记录、传文件、交互卡片 | ✔ |
| `lark-mail` | 起草/发送/搜索邮件、文件夹、标签、收信规则、自动回复 | ✔ |
| `lark-calendar` | 日程增删改、参会人、忙闲、会议室预定 | ✔ |
| `lark-meeting` | 会议记录、纪要、逐字稿、妙记 | ✔ |
| `lark-meeting-realtime` | 进行中会议的实时发言/聊天/共享内容问答、会中操作 | ✔ |
| `lark-task` | 待办、清单、子任务、任务智能体 | ✔ |
| `lark-approval` | 审批待办/已办/实例、发起原生审批、评论 | ✔ |
| `lark-okr` | OKR 周期、目标、KR、对齐、进展 | ✔ |
| `lark-contact` | 姓名/邮箱↔open_id、搜机器人、改本人签名头像 | ✔ |
| `lark-attendance` | 查本人考勤打卡记录 | ✔ |
| `lark-workflow-standup-report` | 日程+待办摘要（今/明/本周安排） | ✔ |
| `lark-openapi-explorer` | 现有 CLI 盖不住时，找并调原生 OpenAPI | ✔ |

## 3. 电商与本地生活（9）

> 坑：这组大多限定**手机端**。当前是桌面端，默认不触发。

| Skill | 能干什么 | 限制 |
| --- | --- | --- |
| `doubao-ecom-search` | 商品检索、推荐、比价、找同款/平替、审美搭配 | 仅手机端 |
| `doubao-ecom-styling` | 穿搭试戴、单品组合、家居摆放、效果预览 | 仅手机端 |
| `doubao-ecom-transaction` | 预售预约、开售提醒、提单、订单物流查询 | 仅手机端 |
| `doubao-ecom-aftersale` | 已购订单售后、联系商家/平台、投诉 | 仅手机端 |
| `doubao-locallife-fulfillment` | 本地生活订单预约/取消、券码核销、退款 | 仅手机端 |
| `doubao-locallife-transaction` | 酒店/门票/团购预订与订单查询 | 仅手机端 |
| `doubao-trade-locallife` | 餐厅/酒店/景区查询、推荐、比较、套餐玩法 | 仅手机端，且不做盯价 |
| `miniapp-caocao-ride-hailing-moa` | 曹操打车叫车、订单、发票、客服 | 小程序场景 |
| `gift-card-redemption` | 豆包订阅礼品卡查询与兑换 | 需用户确认 |

## 4. 视觉与视频（13）

| Skill | 能干什么 | 本机适配 |
| --- | --- | --- |
| `doubao-creative-design` | 图像生成与编辑：海报、长图、详情页、画册、Logo/VI/IP/包装 | ✔ 体量 16.7MB，参考库较大 |
| `doubao-creative-video` | 通用视频生成、提示词规划、广告/TVC/UGC/教程类 | ✔ |
| `doubao-ui-design` | 可评审网页/移动端界面 + 设计说明 + 可运行原型 | ✔ 12.3MB |
| `doubao-visual-creative` | 品牌/时尚/空间/包装/文旅IP 设计企划案，出高密度 PPT | ✔ 2.6MB |
| `dreamina-canvas-cli` | 即梦：图片/视频/音频/3D 与画布管理 | ✔ 需授权 |
| `jimeng-drama` | 即梦短剧：剧本→角色→分镜→成片，多集批量 | ✖ 需本地电脑 + 即梦账号 |
| `jianying-create` | 剪映：草稿、多轨剪辑、口播去水词、包装、导出 | ✖ 明确要求切本地电脑 |
| `seedance-25` | Seedance 2.5 参数说明（生成前必须路由 creative-video） | ✔ |
| `seedream-55` | 指定 5.5 图模型时直调 image_gen/image_edit | ✔ |
| `reference-prompt-iteration` | 有参考图/视频时的多轮提示词与分镜迭代 | ✔ |
| `visual-garden` | 生图/改图/模板/网页演示，提示词结构与跨图一致 | ✔ |
| `design-first-direction` | 先定三个设计方向再实现，固化成 design tokens | ✔ |
| `taste-visual-review` | 交付前审美审查：打分 + 必改三条 + 具体数值 | ✔ |

## 5. 媒体处理（3）

| Skill | 能干什么 | 本机适配 |
| --- | --- | --- |
| `byted-mediakit-shared` | MediaKit 总入口：音视频/图片处理的统一路由 | ✔ 先读它再分派 |
| `byted-mediakit-image` | 抠背景、瘦身、OCR、画质评估、人脸打码、元信息 | ✔ |
| `byted-mediakit-video` | 字幕识别/擦除/压制、视频理解、超清、转码、语义分段、抠像、暗水印 | ✔ |

## 6. 浏览器与桌面（6）

| Skill | 能干什么 | 本机适配 |
| --- | --- | --- |
| `browser-use` | 网页导航、点击、输入、上传下载、截图、多标签、登录接管 | ✔ VM 浏览器 |
| `browser-use-automation` | 同上，走 computer_use_tool 的 BU 面板 | ✔ 同上，二者取一 |
| `browser-use-automation-mac` | 同上，走 mac_computer_use_tool | ✖ 需 macOS |
| `computer-use-automation` | 桌面应用与本地 GUI 操作 | ✖ Windows |
| `computer-use-automation-cloudhost` | 同上，含下载安装 | ✖ Windows |
| `general-computer-use` | macOS 应用操作（辅助功能 + 截图） | ✖ macOS |

## 7. 工具杂项（13）

| Skill | 能干什么 | 本机适配 |
| --- | --- | --- |
| `doubao-cron-scheduler` | 定时任务：一次性、周期、复杂日历、后台监控 | ✔ |
| `doubao-record` | 现场录音转写 + 纪要 | ✔ 无音频附件时直接开录 |
| `doubao-interpretation` | AI 同传（实时外语翻译） | ✔ |
| `doubao-map-moa` | 地点、地址、距离耗时、公交驾车、导航 | ✔ |
| `doubao-travel-planning` | 中国大陆一日/多日行程编排、吃住玩组合 | ✔ |
| `doubao-pc-optimizer` | 清磁盘、卡顿、开机慢、帧率、安全清理脚本 | ✖ 针对用户本机，VM 不适用 |
| `doubao-enterprise-search` | 企业内部知识检索（会议/群聊/文档/项目） | ✔ 需企业环境 |
| `html` | 静态网页、活动页、原型页、HTML 模板 | ✔ 交付以 .html / 短链为主 |
| `skill-creator-for-work` | 写新 Skill 的方法论与规范 | ✔ |
| `github-remote` | GitHub 仓库、Issue、PR、代码搜索 | ✔ ⬅ 本库走这条 |
| `xhs-reader` | 小红书内容保存、多媒体下载、评论提取 | ✔ |
| `minitool-zip-builder` | H5 打包成小红书容器离线 zip | ✔ |
| `redapp-cli` | 小红书小工具模拟器调试、上传、送审 | ✔ 需 CLI 登录 |

## 下一步

- 用得上、但没真正跑过的，建一条 `verification/` 记录，跑一次再改状态。
- 体量大于 1MB 的（creative-design / ui-design / visual-creative / ppt / sheet / word / lark-base）后续需要拆子文件索引，否则库里越来越难找。
