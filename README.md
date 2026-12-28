<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="Tyler Wayne Sanford · AI systems and enterprise security · Phoenix, Arizona" src="assets/header-light.svg" width="100%">
</picture>

I’m **Tyler Sanford**, based in Phoenix, Arizona. I spent five years in enterprise cybersecurity sales helping customers evaluate software. The question I learned to ask in a proof of concept was simple. **What would have to go wrong for you to lose trust in this system?**

Today I build AI workflows on self-hosted infrastructure. I define the tests, coding agents write much of the code, and I review the results. I’m interested in **AI infrastructure sales and solutions engineering**.

## Can a fresh agent pick up where another stopped?

Imagine a worker updates a report and then stops before confirming the update. A replacement gets the same assignment. How does it know whether to write again?

In an offline [T3 Code](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18) trial, the thread and assignment survived a server restart. With no model connected, I couldn’t verify a completed task. I tested what happens when a second process repeats a completed write.

| Two attempts at one local job | Result |
| --- | --- |
| Append on every attempt | Two entries |
| Create once, then check the existing contents | One entry |

This small test covers sequential retries on a local filesystem. Concurrent workers, interrupted writes and delivery to a customer are separate tests.

<details>
<summary>Reproduce the retry test with Python 3</summary>

Each attempt runs in a fresh process. The first process finishes its write. The second receives the same job with no completion record beyond the file itself. The temporary directory is removed when the test exits.

```python
from pathlib import Path
from subprocess import run
from sys import executable
from tempfile import TemporaryDirectory

worker = """
import sys
from pathlib import Path
report = Path(sys.argv[1])
try:
    with report.open(sys.argv[2]) as f:
        f.write('job-42 completed\\n')
except FileExistsError:
    if report.read_text() != 'job-42 completed\\n':
        raise
"""

with TemporaryDirectory() as folder:
    for mode in ("a", "x"):
        path = Path(folder) / mode
        for attempt in range(2):
            run([executable, "-I", "-c", worker, path, mode], check=True)
        print(mode, len(path.read_text().splitlines()))
```

Expected output is `a 2` and `x 1`.

</details>

Next I’m testing whether a new coding agent can recover the correct task from a written handoff, verify the existing result and avoid repeating the work.

## More work

**What belongs in a public repository?** This profile has a [Python check](https://github.com/twaynedev/twaynedev/blob/main/scripts/public_gate.py) for internal hostnames and storage paths. Its [tests](https://github.com/twaynedev/twaynedev/blob/main/tests/test_public_gate.py) cover unreadable files, symlinks and whether an error message reveals the text it flagged. [Review the merged change](https://github.com/twaynedev/twaynedev/pull/14).

**Where did the CI minutes go?** In a private project, I combined small GitHub Actions jobs into one job per workflow. In October 2026, one workflow went from 18 Linux-equivalent minutes per run to 0.67–1.33 for most commits. About 28% of commits touched macOS files and still cost more.
