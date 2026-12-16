# llms.ink for DeepSeek Harness

```sh
dsh plugin --profile web add "github:lukax/llms-ink-skills#path:/dsh"
```

`dsh plugin` runs pnpm, which needs `pnpm` and `git` on your PATH. The bundle adds Code Mode at https://llms.ink/mcp/code to the profile; its tools appear as `mcp__llms-ink__search`, `mcp__llms-ink__execute`. Use another profile name for `tui`, `headless` or your own. Method search is public. To execute JavaScript, set `LLMS_INK_KEY` to your llms.ink account API key before starting `dsh`. Remove the bundle with `dsh plugin --profile web remove dsh-llms-ink`.

For the skills, run `npx skills add lukax/llms-ink-skills`: DSH reads `~/.agents/skills`.

Generated from the repository root by the llms.ink sync script: edit the root files, not these.
