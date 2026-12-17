# Sacred Invariants

An agent skill for understanding an unfamiliar codebase before changing it. It reconstructs the product and architecture from code, identifies what the system must protect, and prepares a handoff for later work.

## What it does

The skill investigates product purpose, important rules, data ownership, failure behavior, and differences between code and human expectations. It reads code first, then asks the owner questions to fill gaps and examine drift. Its outputs can include discovery notes, an architect's synthesis, questions, invariants, and a focused handoff for other agents.

This is a deliberate investigation for an unfamiliar brownfield codebase. It does not write code or tests, perform a broad file inventory, or replace ordinary bug fixes and code reviews. It should not run automatically because a task mentions architecture or invariants.

The published skill surface includes [SKILL.md](SKILL.md), agent metadata, and templates for the [synthesis](assets/LEAD_ARCHITECT_SYNTHESIS.template.md), [consolidated report](assets/SACRED_INVARIANTS.template.md), and [downstream handoff](assets/AGENT_HANDOFF.template.md).

## Install

For hosts that discover `~/.agents/skills`, run:

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/j2h4u/skill-sacred-invariants.git ~/.agents/skills/sacred-invariants
```

The destination must not already exist. If it is already installed, update the existing checkout instead of cloning over it. The host controls skill discovery and whether a reload or new session is needed.

## Update

```bash
git -C ~/.agents/skills/sacred-invariants pull --ff-only
```

## Use

Ask your agent:

> Use $sacred-invariants on this repository before planning changes. Focus on data ownership and failure rules around the import flow.

See [SKILL.md](SKILL.md) for the investigation workflow and outputs.

## License

Copyright (c) 2026 Maksim Brashchenko. The [PolyForm Noncommercial License 1.0.0](LICENSE.md) governs noncommercial use. Commercial use requires a separate written commercial license; see [COMMERCIAL.md](COMMERCIAL.md).
