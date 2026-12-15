# CLI execution

Use the matching CLI for each reviewer without a T3 route. Check the installed help and account-specific model list before running. The Antigravity and Grok Build commands below were checked against `agy` 1.5.25 and `grok` 2.0.13 on 2026-12-07.

## Preflight

```sh
command -v codex claude agy grok
codex exec --help
claude --help
agy --help
agy models
grok --help
grok models
```

Use the named binaries directly. For Codex and Claude Code, resolve exact model IDs from the live T3 catalog or current model documentation. Antigravity lists Gemini 4 Neon at `high` as `gemini-4-neon-high`. Grok Build lists the base ID `grok-4.7` and takes effort separately via `--reasoning-effort`. Use the intended CLI account for the review and record a coverage gap if the harness, model, or effort is unavailable.

## Concrete invocations

Set `review_workspace` to the reviewed checkout or preserved source snapshot and `review_run` to an absolute, unique **round directory**, such as `/tmp/review-RUN/round-1`, containing the complete `brief.txt`. Use a new `round-2` directory for follow-up work, preserving every earlier brief, log, and result. These are ordinary shell variables; do not repurpose `HOME` or `CODEX_HOME`. Run each command from the reviewed workspace where indicated.

Codex (stdin prompt, read-only sandbox, final response plus event log):

```sh
codex exec --cd "$review_workspace" \
  --model gpt-6.3-astra --config 'model_reasoning_effort="xhigh"' \
  --sandbox read-only --ephemeral --json \
  --output-last-message "$review_run/codex.txt" \
  - < "$review_run/brief.txt" \
  > "$review_run/codex.events.jsonl" 2> "$review_run/codex.stderr.log"
```

For a document workspace that is not a Git repository, add the supported `--skip-git-repo-check` deliberately. `codex review` exists, but `exec` makes the shared brief and output capture explicit for code and document reviews alike. Keep user configuration/rules unless a specific isolated test requires otherwise.

Claude Code (run with the process working directory set to `review_workspace`). Set `claude_review_model` to `claude-fable-5-2` for the default reviewer, or to `claude-opus-5-5` if Fable at `xhigh` is unavailable on the selected account. If an attempted Fable run exits with a model-specific availability error, rerun with the Opus ID at `xhigh` and preserve the Fable logs. Select the model explicitly so each attempt and result can be attributed to its model.

```sh
claude -p --model "$claude_review_model" --effort xhigh \
  --permission-mode plan --permission-prompts none \
  --no-session-persistence --output-format json \
  < "$review_run/brief.txt" \
  > "$review_run/$claude_review_model.result.json" 2> "$review_run/$claude_review_model.stderr.log"
```

Keep the explicit request for review findings in stdin when using plan mode. If tools are denied, record which evidence could not be collected. Inspect `is_error` and the returned result in the CLI JSON alongside the process exit status.

### Antigravity CLI

Run with the process working directory set to `review_workspace`.

```sh
agy --model gemini-4-neon-high --mode plan --add-dir "$review_run" \
  --output-format json --print \
  "Independently review the target described in $review_run/brief.txt. Read that file first; it contains scope and output requirements. Do not edit files or launch other agents." \
  > "$review_run/antigravity.result.json" 2> "$review_run/antigravity.stderr.log"
```

The brief stays in the round directory. Confirm the reviewer read it and inspect the JSON `status`, `response`, and any `error`. Record soft-denied tool calls from stderr when they limit coverage.

### Grok Build

```sh
grok --cwd "$review_workspace" --model grok-4.7 --reasoning-effort xhigh \
  --permission-mode plan --no-subagents --output-format json \
  --prompt-file "$review_run/brief.txt" \
  > "$review_run/grok.result.json" 2> "$review_run/grok.stderr.log"
```

`--prompt-file` runs the full brief headlessly. Inspect the JSON `text` and `stopReason` as well as the process exit status. Preserve `sessionId` and any model metadata returned by the CLI.

## Process management and results

Launch independent processes concurrently using the current execution tool or a small `subprocess.Popen` supervisor with **argument arrays**, explicit `cwd`, and separate stdin/stdout/stderr files. Avoid constructing shell commands from source text. Preserve PID/session IDs and per-process exit statuses. Use task-specific deadlines (a practical default is 15 minutes per reviewer, adjustable for scope); communicate while work runs. A waiting parent timeout is not a killed process. On cancellation/timeout, terminate the process group you launched, wait for exit, and mark its output partial. Do not kill unrelated sessions by executable name.

**Keep a standalone CLI coordinator alive until it has collected the results.** A final response from `claude -p` or `codex exec` ends that process; background reviewer completion does not provide T3's durable wake-up mechanism. Run the supervisor as a foreground tracked command, or keep taking bounded status/wait tool steps until every launched process is terminal and the report has been written. Do not end with “I'll be notified” while reviewers remain active. If monitoring is denied, use an already-allowed read/status path or report the exact permission limitation; do not invent automatic continuation or bypass the denial. A caller recovering an exited coordinator should collect the existing processes and artifacts, then start a synthesis-only continuation with those handles/results; never relaunch the reviewer team just to finish the report.

Parse each harness's actual output format, retaining the original logs. Detect nonzero exit, error envelopes, empty/malformed output, auth failures, unsupported model/effort, and incomplete turns. Include these as reviewer failures/gaps, even if other reviewers succeeded. Do not count requested model IDs as runtime-confirmed model identity. Never fabricate cost/tokens/timing unavailable from the provider.

CLI planning modes and Codex's shell sandbox enforce different controls. Connected MCP tools and local configuration still matter. Give every reviewer the full review-only brief. Start each round in a fresh process and give follow-up reviewers the original scope, claims, counterevidence, and unresolved questions. Keep each round's output in its own files.

## Sources

- [Codex non-interactive execution](https://learn.chatgpt.com/docs/non-interactive-mode)
- [Claude Code CLI reference](https://code.claude.com/docs/en/cli-reference)
- [Antigravity CLI headless mode](https://antigravity.google/docs/cli/headless/)
- [Grok Build headless mode](https://docs.grok.com/build/cli/headless-scripting)
