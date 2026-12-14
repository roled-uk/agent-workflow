# Delegation

Claude plans, briefs, reviews, runs the application and checks, and commits. Codex writes code and tests within the brief. Only one agent writes in a project at a time; Claude must not edit while Codex is running. Never run two developer tasks in one project at once.

## Keeping the manager's spend low

Write code yourself only when the brief would be longer than the edit. Run checks quietly and read only failures. Hand a failure that needs a lot of reading to the developer as a diagnosis, with the output saved to a temporary file.

For a diff over about 300 lines, first get a read-only review from the developer against the brief. Then read its findings and the hunks they name, checking the actual changes yourself.

## Cycle

1. Choose a task small enough for one [brief](../templates/brief.md), with an observable finish line. Include relevant decisions, conventions, file boundaries and checks: Codex does not have the manager's conversation.
2. Check the agent's available allowance and any spending limit before starting. If it cannot run within the human's limits, stop delegating and report it.
3. Run Codex non-interactively from the project root. For example, in a POSIX shell:

   ```sh
   codex exec -C "$PROJECT_ROOT" -s workspace-write -c approval_policy='"never"' -m "$MODEL" -c model_reasoning_effort='"medium"' -o "$RESULT_FILE" - < "$BRIEF_FILE"
   ```

   `-C` selects the project directory; `-s workspace-write` permits workspace edits (use `read-only` for diagnosis); `-c approval_policy='"never"'` disables interactive approval; `-m` selects an available model; `-c model_reasoning_effort='"medium"'` sets a supported effort; and `-o` writes the final report. The final `-` reads the brief from standard input. Set the variables to local paths and a model you have available; use shell-appropriate quoting. Keep the brief and result free of secrets and remove temporary copies when finished.
4. Read Codex's report, then inspect the actual status, diff and new files against the brief. The report is not evidence that a change is correct. Resolve out-of-scope changes without disturbing unrelated work.
5. Run the relevant checks and inspect failures. Accept only when the finish line is met; commit the task's own files by explicit path if authorised. Otherwise send one correction brief quoting the exact failure, and review and verify again.
6. Escalate model or effort one level per correction. After two corrections, fix it yourself only if it is a few lines; otherwise send one fresh brief at a stronger level. If that fails too, stop and ask the human, with the exact blocker and a recommendation.

For a correction, retain the session ID printed by the initial run and resume from the project root, for example:

```sh
codex exec resume -c sandbox_mode='"workspace-write"' -c approval_policy='"never"' -m "$MODEL" -c model_reasoning_effort='"medium"' -o "$RESULT_FILE" "$SESSION_ID" - < "$CORRECTION_FILE"
```

Resume uses the configured working directory and sandbox setting rather than the initial command's `-C` and `-s`. Check your installed CLI's help for supported flags and effort values.

## Model and effort

Choose from models and effort levels your provider currently offers. Start with the least costly option suited to the risk, not necessarily the lowest setting.

| Task | Starting choice |
| --- | --- |
| Small, bounded or mechanical | Fast/cheap model, low or medium effort |
| Routine work following a pattern | General coding model, medium effort |
| Risky changes, interacting requirements or difficult diagnosis | Strong coding model, high effort |
| Architecture or consequential data and access decisions | Most capable reasoning model, effort chosen for the problem |
| Writing or visual work | Model suited to writing or visual tasks, low or medium effort |

## Diagnosis

For a cause-finding task, use the [diagnosis brief](../templates/brief.md#diagnosis-brief), `-s read-only` and read-only commands. Codex should cite the evidence and change nothing. Check the cited lines yourself before acting.
