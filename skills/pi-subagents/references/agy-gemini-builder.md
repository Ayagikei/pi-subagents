# Optional builder: Gemini via `agy`

Use this route **only when the user explicitly asks for Gemini or `agy` for the task**. Gemini is a strong builder with limited quota, not the default implementation worker, an automatic fallback, or a routine reviewer. Its default model is **Gemini 4 Neon High** (`gemini-4-neon-high`). Use a different model only when requested. No separate `--effort` override is needed for that model ID.

## Before running

- Check `command -v agy` and `agy models` for the requested model ID. This uses the existing CLI installation and sign-in. If the CLI, account, model, or quota is unavailable, report the blocker rather than silently switching providers or retrying in a loop.
- This is an **external CLI builder**, not a native Pi child. Run it from the parent through the shell, not through `runs.run()` or a made-up provider/model alias. Native capability ceilings, budgets, and stop/resume controls do not govern the CLI. Do not use it to bypass a permission, provider, or tool restriction.
- Give it one bounded implementation slice: exact workspace and files it may change, what must stay unchanged, the repository's validation entry point, and the evidence to return. Use an isolated worktree if another writer needs overlapping files. Do not grant Git commits, pushes, release actions, or access to credentials. Do not send secrets, private transcripts, or unrelated files as prompt context.

## Run from the assigned workspace

Set `AGY_WORKSPACE` to the assigned absolute path and `AGY_TASK_FILE` to an absolute path containing the handoff. Set `AGY_RESULT_FILE` to an absolute output path outside the repository so the receipt does not enter the diff. For a builder expected to edit files, use `accept-edits` with sandboxing. Do not pass `--dangerously-skip-permissions`.

```bash
cd "$AGY_WORKSPACE" || exit 1
agy --model gemini-4-neon-high --mode accept-edits --sandbox \
  --output-format json -p "$(<"$AGY_TASK_FILE")" > "$AGY_RESULT_FILE"
```

For read-only analysis or a draft returned as text, use `--mode plan` instead and explicitly prohibit edits in the handoff. For prompt-only work, prefer an empty disposable workspace and give it only the needed source text. Do not combine `--mode plan` with `--disable-slash-commands`: CLI `1.5.14` warns that the latter makes the mode flag ineffective.

## Accept the result

Record the exit code and inspect the JSON `status`, `response`, and conversation ID when available. A successful receipt is not evidence that the changes are correct. The parent checks the actual diff (including untracked files), validates the agreed behavior, and reports the model used and any unverified items. If a run fails after editing, inspect and preserve the partial changes before deciding how to continue. Do not reset the workspace or start a second writer over it.
