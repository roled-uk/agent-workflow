# A two-agent development workflow

[![CI](https://github.com/roled-uk/agent-workflow/actions/workflows/ci.yml/badge.svg)](https://github.com/roled-uk/agent-workflow/actions/workflows/ci.yml) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)

This repository describes one developer's way to use Claude Code as a manager and Codex CLI as a developer. Claude plans a bounded task, gives Codex a self-contained brief, reviews the actual changes, runs checks and commits. Codex implements the brief and reports what it could not do. Only one agent writes in a project at a time.

## Why

The managing agent's usage is scarcer and costlier, so it goes on planning, briefing and review while the developer agent writes the code. Every change gets a second reader who checks the real diff against the brief.

The continuity record in the repository lets a fresh session, or a different person, pick up exactly where work stopped, without relying on the previous conversation.

```text
Human decision -> Claude plans and briefs -> Codex implements
                 Claude reviews diff -> checks -> commit or correction
                 Continuity record -> next session
```

You need Claude Code and Codex CLI, including `codex exec`, configured for your environment. This is a working method, not a guarantee of correctness: review the changes and tune the rules, permissions, models and checks to your own work.

## One task, start to finish

1. The human requests a change; the manager reads the relevant project context and fixes the finish line.
2. The manager writes a self-contained brief covering the work, boundaries and checks.
3. The manager checks the developer's allowance and the human's spending limits before starting the run.
4. The developer implements the brief and reports what changed, assumptions and anything unfinished.
5. The manager reviews the real diff and new files against the brief, then runs the relevant checks.
6. The manager accepts the work or sends a correction quoting the failure, then reviews and checks again.
7. The manager updates continuity and any affected documentation, then commits the accepted task's files if authorised.
8. While the session is short, the manager continues with the next agreed task; after a large task, it gives the human a ready-to-paste next-session prompt.

## Contents

- [Managing rules](global/AGENTS.md) and [delegation cycle](global/delegation.md).
- [Codex developer instructions](global/codex-developer.md) and [brief templates](templates/brief.md).
- [Session start](prompts/session-start.md) and [handoff](prompts/session-handoff.md) prompts.
- Project templates: [Claude instructions](templates/project/CLAUDE.md), [project commands and gotchas](templates/project/AGENTS.md), [continuity](templates/project/project-continuity.md), [roadmap](templates/project/roadmap.md), and [decisions](templates/project/decisions.md).

## Adopt it

1. Keep a local copy of this repository somewhere both agents can read. In your user `~/.claude/CLAUDE.md`, import the absolute path to your copy of `global/AGENTS.md` using Claude Code's `@` import syntax. Edit its delegation link or import to point to your copy as needed.
2. Copy the [project CLAUDE.md](templates/project/CLAUDE.md) to the project root and set the absolute import path to your copy of `global/delegation.md`. Copy the [project AGENTS.md](templates/project/AGENTS.md) to the project root and fill in actual commands, URLs and gotchas. Claude reads it for project context; Codex reads it as project instructions.
3. Copy [codex-developer.md](global/codex-developer.md) to `~/.codex/AGENTS.md`, merging it with any existing instructions. Adapt it to your permissions and tools.
4. Copy [continuity](templates/project/project-continuity.md) into the project's documentation directory. Add a [roadmap](templates/project/roadmap.md) for a build and a [decision record](templates/project/decisions.md) when useful. Update the paths in the project instructions. Use the [start](prompts/session-start.md) and [handoff](prompts/session-handoff.md) prompts at session boundaries.
5. Fill in project-specific conventions and checks, then try a small task with the [brief](templates/brief.md). Adjust the instructions as you learn. Do not paste secrets into instructions, briefs or reports.

Paths in the templates are placeholders. Existing project instructions and the human's directions take precedence over this method. Choose an isolated workspace and appropriate permissions; a sandbox does not replace review.

## Contributing

See [the contributing guide](CONTRIBUTING.md) for proposing guidance changes and running the documentation checks.

## Security

Report vulnerabilities privately as described in [the security policy](SECURITY.md).
