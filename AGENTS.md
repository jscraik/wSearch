# wSearch Agent Guide


<!-- AGENT-FIRST-SCAFFOLD:START -->
## Agent-First Scaffold Contract (managed by ~/.codex)

Use this route only when the user or an applicable repository contract explicitly
selects plan-graph orchestration. Ordinary edits use the task's scoped instructions
and relevant repository checks.

For the selected route, set `CONFIGS_ROOT` to the absolute path of the Configs
checkout containing `codex/`. Read the canonical scaffold specification at
`$CONFIGS_ROOT/codex/instructions/agent-first-scaffold-spec.md`. Preserve its plan
graph contract and validate changed plan files with the validator from the same
checkout:

```bash
python3 "$CONFIGS_ROOT/codex/scripts/plan-graph-lint.py" <plan-file>
```

Use this repository's verification commands for project validation. The Configs
verification wrapper validates its own repository and does not replace local checks.
In the PR summary, include the exact validation commands and their expected outcomes,
and confirm that CI is green or explain any CI failures.
<!-- AGENT-FIRST-SCAFFOLD:END -->
