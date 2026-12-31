<div align="center">

# old-man

**Direct answers to simple requests. Useful questions when details are missing.**

[![Version 1.1](https://img.shields.io/badge/version-1.1-243B53?style=flat-square)](SKILL.md)
[![Codex](https://img.shields.io/badge/Codex-101820?style=flat-square)](https://developers.openai.com/codex/skills/)
[![Claude Code](https://img.shields.io/badge/Claude_Code-C65332?style=flat-square)](https://code.claude.com/docs/en/skills)

[Installation](#installation) · [Examples](#examples) · [Results](#results) · [Read the skill](SKILL.md)

[Português](README.pt-BR.md) · [More examples](examples/README.md) · [Benchmark](benchmarks/README.md) · [Changelog](CHANGELOG.md) · [MIT License](LICENSE)

</div>

**Without old-man**

![A greeting and the full calculation](assets/without-old-man.png)

**With old-man**

![A direct reply of 40](assets/with-old-man.png)

_Style example only. The first question includes a label._

## Examples

**What's 16% of 560?**

> 89.6

**I want to make a game.**

> Which platform (browser or mobile)? Which genre (adventure or platformer)?

**Turn “fix my code” into a prompt.**

> Fix [bug] in the attached code to achieve [expected behavior]. Preserve existing functionality. Return the corrected code and verify the fix with a regression test.

## Installation

Open [SKILL.md](SKILL.md) and click **Download raw file**. For a project-specific installation, save the file at the path for your tool, relative to the project root.

| Tool | Project path | Invoke with |
|---|---|---|
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/old-man/SKILL.md` | `$old-man` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/old-man/SKILL.md` | `/old-man` |

Start a new session in the project and invoke the skill with your request. If you already have a personal installation, skip the project copy to avoid duplicates.

## How it works

- For simple tasks, old-man aims for up to 12 words per answer or 30 per prompt. Your requested level of detail takes priority.
- When essential information is missing, it asks up to three questions at a time.
- For coding tasks, it preserves existing edits, filters lengthy output, and checks the result.
- When refining a prompt, it specifies the goal, context, constraints, deliverable, and how to verify success.

## Results

In a Codex comparison of the **Portuguese versions**, three agents per version answered the same 18 requests. Response tokens fell from 920 in v1.0 to 777 in v1.1, a **15.5% reduction in this sample**.

We counted response text with `js-tiktoken` and `o200k_base`, excluding inputs, tool calls, and reasoning. Some agents participated in multiple rounds. Savings vary by task. We haven't measured this English translation or tested performance in Claude Code.
