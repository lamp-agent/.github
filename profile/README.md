# Lamp Agent

**Build personal AI agents and check what they actually did.**

An assistant says it cancelled your meeting. Did it ever book it? [See how cancellation is scored](https://github.com/lamp-agent/DaymarkBench/blob/v1.2.0/docs/live/metrics.md#monitoring-and-follow-through) or pick a project below. Each repository runs independently.

[简体中文](#中文导航) · [All repositories](https://github.com/orgs/lamp-agent/repositories)

### Build an agent

| Project | What you can try |
| --- | --- |
| [LampOS](https://github.com/lamp-agent/lampos) | [Compare two agent revisions](https://github.com/lamp-agent/lampos/tree/main/examples/business-sdk#compare-two-published-revisions) case by case. Find regressions even when the pass rate stays flat. |
| [Notion Agent Memory](https://github.com/lamp-agent/notion-agent-memory) | [Search a sample notebook](https://github.com/lamp-agent/notion-agent-memory#try-it-in-10-seconds-zero-accounts-zero-api-keys) for “MySQL” as of 2023 and again as of today. See which note explains the switch to PostgreSQL. |
| [OmniMind](https://github.com/lamp-agent/omnimind) | [Search a local media library](https://github.com/lamp-agent/omnimind#try-it-locally) and trace a result to a passage, PDF page or video timestamp. |

### Test an assumption

| Project | What could go wrong? |
| --- | --- |
| [DaymarkBench](https://github.com/lamp-agent/DaymarkBench) | An assistant that never books a meeting can still pass a cancellation check. [Replay 90 simulated days](https://github.com/lamp-agent/DaymarkBench/blob/v1.2.0/README.md#run-an-agent) or [open five other offline studies](https://github.com/lamp-agent/DaymarkBench/releases/tag/v1.2.0). |
| [PactLoopBench](https://github.com/lamp-agent/PactLoopBench) | Two agents block a message but misreport who said no. [Inspect both votes](https://github.com/lamp-agent/PactLoopBench/blob/main/results/consent.md). |
| [FamilyCoordBench](https://github.com/lamp-agent/FamilyCoordBench) | A volunteer gets called into work. Should the household assistant reassign the errand? [Try 96 fictional conversations in Chinese](https://github.com/lamp-agent/FamilyCoordBench#try-it-offline). |
| [UpkeepBench](https://github.com/lamp-agent/UpkeepBench) | A patch fixes the first order and breaks a colleague’s workflow. [Replay a shift handoff](https://github.com/lamp-agent/UpkeepBench/tree/main/studies/relay-v0.11). |

### 中文导航

**开发个人助手**　用 [LampOS 逐条比较新旧版](https://github.com/lamp-agent/lampos/blob/main/docs/CREATOR_EVAL.md#评分和对比)，用 [Notion Agent Memory 查证新旧决定](https://github.com/lamp-agent/notion-agent-memory/blob/main/README.zh-CN.md#10-秒免账号体验零密钥零配置)，用 [OmniMind 定位原文、页码和时间片段](https://github.com/lamp-agent/omnimind/blob/main/README.zh-CN.md#在本机运行)。

**检验个人助手**　从一个容易误判的问题开始。

- [DaymarkBench](https://github.com/lamp-agent/DaymarkBench/blob/v1.2.0/README.zh-CN.md)　从没建过的会议，也能算取消成功吗？
- [PactLoopBench](https://github.com/lamp-agent/PactLoopBench/blob/main/README.zh-CN.md#这条消息双方都同意发吗)　消息拦对了，两个助手说得清谁不同意吗？
- [FamilyCoordBench](https://github.com/lamp-agent/FamilyCoordBench/blob/main/docs/talk-results.zh-CN.md)　家人临时要上班，原来的取件安排还能保留吗？
- [UpkeepBench](https://github.com/lamp-agent/UpkeepBench/blob/main/docs/RELAY.zh-CN.md)　升级后第一单跑通了，同事的订单也能正常处理吗？

If a project helps you, star its repository or share a reproducible case in its Issues. Please use fictional data.
