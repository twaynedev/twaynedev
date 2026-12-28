<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="Tyler Sanford · Enterprise security and AI infrastructure · Phoenix, Arizona" src="assets/header-light.svg" width="100%">
</picture>

I’m Tyler Sanford. I spent five years in enterprise cybersecurity sales helping customers decide whether software would work in their environment. Today I run an AI lab and build **Full Count Factory**, a system for coordinating coding agents across repositories. I design the experiments, use coding agents to implement them, and review the results.

**Phoenix, Arizona** · Open to remote enterprise sales and solutions engineering roles · [Connect on LinkedIn](https://www.linkedin.com/in/tylersanford/)

## Would you buy the faster coding agent?

One configuration took a median of **15.8 seconds** per task. It failed all four code changes.

I tested 11 model and harness combinations on the same 17 tasks. The mix included code changes, documentation, issue triage, queue management and pull request summaries. Here are three of the configurations I compared.

| Harness | Local model | All tasks passed | Code changes passed | Median time |
| --- | --- | ---: | ---: | ---: |
| Codex | gpt-oss 20B | 4/17 | 0/4 | 15.8 s |
| Claude Code | gpt-oss 20B | 12/17 | 3/4 | 47.2 s |
| Codex | Qwen3.8 27B | 12/17 | 3/4 | 68.5 s |

The four failed code changes took 42 to 165 seconds each. A team buying a tool for engineering work could easily miss that in the overall median. In a customer trial, I’d ask the team to pick the tasks that matter most and agree on what counts as a pass before timing anything.

<details>
<summary>How I scored the 187 attempts and what I could verify</summary>

Each configuration ran each task once. A pass required a clean exit and a task-specific check. Pull request summaries also went through blind review. One documentation result for each Codex row above was unverifiable and earned no credit. Times include failed attempts.

The archived study retained enough output to recheck 85 of 187 grades. All 85 matched. The other 102 couldn’t be replayed. I’d repeat the comparison on the customer’s own workload before recommending a tool.

</details>

## Faster generation saved two seconds on a 32K prompt

I enabled multi-token prediction on a 24 GB RTX 3090 running Qwen3.8 27B with llama.cpp. Generation rose from **34.6 to 64.2 tokens per second**. With the longer prompt, the server still spent about 28 seconds reading the input.

| Input length | Prediction off | Prediction on | Total time saved |
| --- | ---: | ---: | ---: |
| 8,192 tokens | 12.17 s | 9.77 s | 19.7% |
| 32,768 tokens | 34.18 s | 32.10 s | 6.1% |

These are median request times from three uncached runs per setting, using one stream and 256 output tokens. Before buying more compute, I’d test whether a shorter prompt preserves answer quality. That’s where most of the time went on the longer request.

## Code you can inspect

This profile’s publication check looks for private infrastructure references. One of its tests checks whether an error message can leak the very text it flagged.

[Read the Python check](scripts/public_gate.py) · [Inspect the tests](tests/test_public_gate.py) · [Review the merged change](https://github.com/twaynedev/twaynedev/pull/14)
