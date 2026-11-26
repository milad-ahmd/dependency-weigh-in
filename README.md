> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/dependency-weigh-in)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/dependency-weigh-in/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# ⚖️ dependency-weigh-in

**Weigh node_modules, venvs and Go modules in floppy disks and Doom copies, then find what to slim. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/dependency-weigh-in)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/dependency-weigh-in?style=social)](https://github.com/milad-ahmd/dependency-weigh-in)
![Category](https://img.shields.io/badge/category-Fun%20%26%20Viral-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/dependency-weigh-in/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- dependency-weigh-in
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/dependency-weigh-in /tmp/dependency-weigh-in
mkdir -p ~/.claude/skills && cp -r /tmp/dependency-weigh-in/skills/dependency-weigh-in ~/.claude/skills/
```

**Per project:** copy `skills/dependency-weigh-in` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/dependency-weigh-in/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
How heavy is my node_modules?
Why is my venv 3 GB and what can I drop?
```

The full workflow, rules and output format are in [`SKILL.md`](skills/dependency-weigh-in/SKILL.md).

## 🔎 Sample output

`weigh_in.py` is plain Python 3 with no dependencies and never installs or deletes anything. Real output on a small synthetic node_modules tree (made-up package names, real file sizes):

```text
$ python3 weigh_in.py

DEPENDENCY WEIGH-IN  weigh-demo
Total: 30.9 MB in 10 files, weight class: FEATHERWEIGHT
That is about 7.4 copies of shareware Doom (or 21 floppy disks).

== node_modules (npm): 30.9 MB, 10 files, 5 packages, 34.4 MB on disk
Heaviest packages (own files):
   1. giant-compiler 5.0.0                            23.6 MB  dev
   2. big-date 2.29.4                                  4.4 MB
   3. helper-lib 2.0.1                                 1.4 MB
      pulled in by big-date > helper-lib
   4. helper-lib 1.2.0                                 1.2 MB
      pulled in by giant-compiler > helper-lib
   5. tiny-ui 1.3.0                                  419.5 KB
Heaviest direct dependencies, with what they pull in (shared deps count in each):
  giant-compiler                        24.7 MB     2 packages  (dev)
  big-date                               5.8 MB     2 packages  (prod)
  tiny-ui                                1.6 MB     2 packages  (prod)
Dev-only weight: 23.6 MB (from dependency graph from installed package.json files).
Duplicate copies you could dedupe (suggestion, try `npm dedupe`):
  helper-lib                     2 copies of 1.2.0, 2.0.1, 1.2 MB in extra copies

Compared with:
  755 Super Mario Bros. cartridges
  397 Apollo Guidance Computers' worth of memory
  21 floppy disks
  7.4 copies of shareware Doom
  0.04 CD-ROMs
  0.01 single-layer DVDs
```

Every reference size is sourced in `references/sources.md`. It also weighs Python venvs (`--venv .venv`) and Go modules, and `--svg card.svg` draws the weigh-in as a card.

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
