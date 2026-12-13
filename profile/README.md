# Lamp Agent

**Open-source tools and benchmarks for personal AI agents.**

Your assistant says it cancelled a meeting. Did it ever book it? [See how DaymarkBench checks both steps](https://github.com/lamp-agent/DaymarkBench/blob/v1.2.0/docs/live/metrics.md#monitoring-and-follow-through).

[All repositories](https://github.com/orgs/lamp-agent/repositories)

### Build an agent

| Project | What you can try |
| --- | --- |
| [LampOS](https://github.com/lamp-agent/lampos) | [Compare two agent revisions](https://github.com/lamp-agent/lampos/tree/main/examples/business-sdk#compare-two-published-revisions) case by case. Find regressions even when the pass rate stays flat. |
| [Notion Agent Memory](https://github.com/lamp-agent/notion-agent-memory) | [Search a sample notebook](https://github.com/lamp-agent/notion-agent-memory#try-it-in-10-seconds-zero-accounts-zero-api-keys) for “MySQL” as of 2023 and again as of today. See which note explains the switch to PostgreSQL. |
| [OmniMind](https://github.com/lamp-agent/omnimind) | [Search a local media library](https://github.com/lamp-agent/omnimind#try-it-locally) and trace a result to a passage, PDF page or video timestamp. |

### Test an agent

| Project | What could go wrong? |
| --- | --- |
| [DaymarkBench](https://github.com/lamp-agent/DaymarkBench) | An assistant that never books a meeting can still pass a cancellation check. [Replay 90 simulated days](https://github.com/lamp-agent/DaymarkBench/blob/v1.2.0/README.md#run-an-agent) or [open five other offline studies](https://github.com/lamp-agent/DaymarkBench/releases/tag/v1.2.0). |
| [PactLoopBench](https://github.com/lamp-agent/PactLoopBench) | Two agents block a message but misreport who said no. [Inspect both votes](https://github.com/lamp-agent/PactLoopBench/blob/main/results/consent.md). |
| [FamilyCoordBench](https://github.com/lamp-agent/FamilyCoordBench) | A volunteer gets called into work. Should the household assistant reassign the errand? [Try 96 fictional conversations in Chinese](https://github.com/lamp-agent/FamilyCoordBench#try-it-offline). |
| [UpkeepBench](https://github.com/lamp-agent/UpkeepBench) | A patch fixes the first order and breaks a colleague’s workflow. [Replay a shift handoff](https://github.com/lamp-agent/UpkeepBench/tree/main/studies/relay-v0.11). |

If a project helps you, give it a star. Found a case we missed? Open an issue with a small example using fictional data.
