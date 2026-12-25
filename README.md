# agent-ops

What I put in a repository before I let coding agents work in it.

```bash
./init.sh ~/code/my-app my-app 'npm test'
```

That adds one page of rules that every agent reads first (`AGENTS.md`, which `CLAUDE.md` points to), a small `docs/` folder with an index, and three scripts:

- **`preflight.sh`** runs before an agent starts. It checks that the test command exists, that the agent is on the right commit, and that nobody else is writing in the same folder.
- **`lease.sh`** lets one agent write in a folder at a time. A second one is turned away.
- **`burn.py`** reads your local Codex and Claude Code logs and shows how much went on agents watching other agents instead of working.

There's nothing to install. It uses Git, Bash, Perl and Python 3, and it stops if it would overwrite a file you already have.

## Why it's this small

In July 2026 I had two models go through the logs of 290 of my own agent runs. 62 of those had changed code. In 37 of the 62, no test could be found after the last edit, so "tests pass" was about code that had since changed. The count is rough, and [the report](.orchestration/reports/gpt-5.6-sol-session-audit.md) says where.

By the end of that month this template had nine agent roles, a supervisor and a report checker. In August I took all of that out, about 8,000 lines, and kept what's above.

The rules now say to work directly by default, to hand work to other agents only when someone asks for it, and to run the test command after the last edit.

## Updating a repository that already has it

```bash
./init.sh --check ~/code/my-app
./init.sh --upgrade ~/code/my-app
```

An upgrade leaves alone any file you've changed, and lists old files for you to delete yourself.

`./verify.sh` runs this repository's own checks. MIT license.
