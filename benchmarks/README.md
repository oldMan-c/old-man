# Response token benchmark

Three Codex agents per version each answered the same 18 requests in Portuguese. Sixteen requests covered everyday tasks and two asked for reusable prompts. Both groups used old-man. The comparison measures the change from v1.0 to v1.1.

| Version | Everyday answers | Rewritten prompts | Total |
|---|---:|---:|---:|
| 1.0 | 640 | 280 | 920 |
| 1.1 | 557 | 220 | 777 |
| Reduction | 13.0% | 21.4% | 15.5% |

We counted each response separately with `js-tiktoken` 1.0.21 and `o200k_base`. The [counts by request](counts.csv) let you check the totals. Each column represents one agent's responses for that version. Divide the difference in totals by the v1.0 total to calculate the reduction.

The sample excludes inputs, tool calls, reasoning, and skill-loading costs. Some agents took part in multiple rounds. Results can vary by model and task. The English translation and Claude Code have not been benchmarked.
