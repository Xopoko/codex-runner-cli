# Codex Runner CLI

A Bash wrapper around `codex exec` that standardizes flags, supports prompt files,
and can run continuous sessions with automatic session rotation.

## Why
- Keep Codex CLI flags consistent across runs.
- Accept prompts from stdin, files, or inline arguments.
- Run infinite sessions with optional rotation every N runs.
- Pass through JSON output and capture session IDs.

## Requirements
- Bash (4+ recommended)
- Codex CLI available as `codex`
- `script` (optional, enables TTY mode)

## Installation
- Copy `codex-run.sh` into your PATH and make it executable.

```bash
chmod +x codex-run.sh
```

## Quickstart
```bash
./codex-run.sh "Do X"
./codex-run.sh --file prompt.txt
echo "Do X" | ./codex-run.sh
```

## Infinite mode
```bash
./codex-run.sh --infinite --session-cycles 10 "Refactor this module"
```

## Options
Run `./codex-run.sh --help` for the full flag list.

## Environment variables
- `CODEX_SESSION_CYCLES`: default session cycle count for `--infinite` (default: 10).
- `CODEX_TTY`: `auto` (default), `true`, or `false` to force TTY mode.

## Safety notes
- The script runs Codex with `--dangerously-bypass-approvals-and-sandbox` by default.
  Consider passing `--sandbox` and `--ask-for-approval` if you want guardrails.
- When not inside a git repo, the script adds `--skip-git-repo-check` automatically.

## Status
Stable utility for repeatable Codex CLI runs.

## License
MIT
