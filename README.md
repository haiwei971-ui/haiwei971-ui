# Harvey | AI Code Quality

I reproduce bugs that green CI misses in AI-generated code — weakened tests, swallowed errors, skipped checks — and build verification tools from them.

## Tools

- **[AI Diff Audit](https://github.com/haiwei971-ui/ai-diff-audit)** — zero-dependency, read-only Git diff auditor for AI coding agents. Catches skipped tests, deleted assertions, swallowed errors, leaked secrets, and scope drift. Runs as a GitHub Action, pre-commit hook, or CLI.
- **[AI Verify Guards](https://github.com/haiwei971-ui/ai-verify-guards)** — shell guards and Claude Code hooks that catch silent failures from AI coding agents. Trust the shell, not the summary.

## One check you can run now

```bash
bash -o pipefail -c 'pytest -q | tail -n 25'
```

Without `pipefail`, the pipeline reports `tail`'s exit code — a failing test suite can still look green.

More runnable examples, benchmarks, and field notes: [harveyi.com](https://harveyi.com) · [@lxy71 on X](https://x.com/lxy71)
