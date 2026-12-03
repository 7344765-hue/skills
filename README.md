# skills

我的 Skill 库。**每接一个任务，开工前先查这里**：命中已验证的 Skill 就直接用，没命中才按常规做法执行。

## 开工前的固定动作

1. 先看下面「索引」，按任务类型匹配。
2. 匹配到 `verified` → 读该条目目录下的 `SKILL.md`，严格按它写的步骤执行。
3. 只匹配到 `candidate` → 可以按它试，但本次收尾必须回填「是否真的跑通」。
4. 什么都没匹配到 → 常规流程做完；如果这次的做法值得复用，收尾补一条 `candidate`。
5. 本次实际跑通的 → `candidate` 升 `verified`，把踩到的坑写进该条目的「注意事项」。

## 状态定义

| 状态 | 含义 |
| --- | --- |
| `verified` | 在本机实实在在跑通过至少一次，步骤、依赖、坑都记全了 |
| `candidate` | 来源可信（官方仓库 / 高星仓库），但**还没在本机验证** |
| `rejected` | 试过，跑不通或不适用，写明原因，避免下次再踩 |

> 只认 `verified`。「高星」不等于「能用」——跨 agent 生态的 Skill 常依赖它自己的运行时、插件或模型，照搬过来会缺件。

## 目录约定

```
README.md               索引 + 规则
CONVENTIONS.md          什么算「跑通过」
verified/<name>/        已跑通，含 SKILL.md（本库自持，可直接用）
candidates/<name>/      待验证，含 source.md（原始仓库路径）+ 试用记录
```

## 索引

### 一、外部候选池

| 来源 | 星数 | 内容 | 状态 |
| --- | --- | --- | --- |
| [anthropics/skills](https://github.com/anthropics/skills) | 203.9k | 官方 Agent Skills 集合，覆盖最广、结构最规范 | candidate |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 338.3k | 工程向 Skills，取自作者自己的 .agents 目录 | candidate |
| [obra/superpowers](https://github.com/obra/superpowers) | 331.9k | 技能框架 + 软件开发方法论，含 subagent 编排 | candidate |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 157.9k | UI/UX 设计智能，前端页面、落地页 | candidate |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 315.6k | agent harness 优化：技能、记忆、安全、研究优先开发 | candidate |
| [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) | 172.9k | 成建制的「AI 公司」角色包 | candidate |

### 二、本库已验证

| Skill | 适用任务 | 验证日期 |
| --- | --- | --- |
| _暂无_ | | |

## 新增一条

- 外部来的：拷进 `candidates/<name>/`，写 `source.md`（原仓库 / 原路径 / 提交号），SKILL.md 尽量原样保留。
- 自己做的：直接进 `verified/<name>/`，按 `verified/_TEMPLATE/SKILL.md` 起头。
- 每条都要在索引表里落一行，否则下次找不到等于没有。

## 本次验证记录

| 日期 | Skill | 任务 | 结果 | 备注 |
| --- | --- | --- | --- | --- |
