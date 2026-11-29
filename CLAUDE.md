# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Workshop repo (GDG DevFest Warsaw 2026): an AI pull-request reviewer that runs as a GitHub Action, calls a model through OpenRouter with structured output, and decides pass/fail in code. Review target is `burnjohn/quick-blog` PR #34 (analytics dashboard with planted defects).

`main` is the **starter**: several files are deliberately incomplete and `npm test` is red by design. Work is split into 4 cumulative steps, each with a spec in `specs/step-N-*.md` (the spec is the full instruction). Solution checkpoint branches: `step-1-findings`, `step-2-context`, `step-3-gate-action`, `step-4-more-reviewers`, `final`, `stretch/mcp`.

File headers say what is editable: `// READY` = finished, don't change; `// STEP N` = to be implemented in step N (look for `TODO(step N)`).

| Step | Files |
|---|---|
| 1 Findings | `src/schema.ts`, `src/prompt.ts`, `src/grounding.ts` |
| 2 Context | `src/context.ts` |
| 3 Gate + Action | `src/gate.ts`, `examples/quick-blog-workflow.yml` |
| 4 More reviewers | `.reviewer/agents/*.md`, `src/dedup.ts` (templates in `fixtures/agents/`) |

Expected test counts: `main` 29 failed / 16 passed; after step 1: 23 failed; step 2: 10; step 3: 4; step 4: all 45 pass.

## Commands

Node >= 22, ESM, TypeScript run directly via `tsx` (no build step, no lint config).

```bash
npm ci
npm test                                  # vitest run --dir test
npx vitest run test/grounding.test.ts     # single file
npx vitest run -t "<test name>"           # single test by name
npm run review:mock                       # offline: recorded PR + recorded model answers
npm run review                            # real: GitHub API + OpenRouter (needs OPENROUTER_API_KEY in .env)
npm run review -- --dry-run               # prompt sizes only, no model call
npm run ui                                # local UI at http://127.0.0.1:3000, same engine
npm run record                            # maintainer: re-record fixtures (needs `final` branch)
```

Windows/PowerShell: `review:mock` uses `REVIEW_MOCK=1 ...` syntax, which fails in PowerShell/cmd. Use `$env:REVIEW_MOCK=1; npx tsx src/index.ts` or run it from Git Bash.

CLI flags: `--pr owner/repo#N`, `--repo-dir <dir>`, `--no-context`, `--dry-run`, `--ci`, `-v`. Env vars (`.env` loaded by `src/env.ts`, real env wins): `OPENROUTER_API_KEY`, `REVIEW_PR`, `GITHUB_TOKEN`, `REVIEW_MODEL`, `AGENTS=general,security`, `CONTEXT_BUDGET` (chars, default 60000), `REVIEW_MOCK=1`.

## Architecture

Pipeline: `PR + repo -> context -> prompt -> OpenRouter (json_schema) -> grounding -> dedup -> gate -> inline review`.

- `src/run.ts` `runReview()` is the single engine. It returns data and prints nothing. Both doors call it: CLI (`src/index.ts`, which also posts to GitHub in `--ci`) and local UI (`ui/server.ts` + `ui/api.ts`, node:http, never posts). It also emits "not implemented yet (step N)" notes so half-finished branches render instead of crashing.
- `src/pr.ts` `loadTarget()` picks PR + file source for three modes: CI (`GITHUB_REPOSITORY`, `PR_NUMBER`, files from `--repo-dir` checkout), mock (`fixtures/quick-blog/`), local (GitHub API).
- `src/source.ts` `RepoSource`: `DirSource` (local dir) and `GitHubSource` (REST API at one commit; uses raw.githubusercontent.com without a token to save the 60/hour API limit; `scanLimit` 30).
- `src/review.ts` `reviewWithAgent()`: numbered diff -> `buildPrompt` -> `callModel` -> `groundFindings`.
- `src/llm.ts`: plain-fetch OpenRouter client. Zod schema converted to OpenAI strict JSON schema (`toStrictJsonSchema`), retry-with-repair. Mock mode reads `fixtures/quick-blog/answers/<agentId>.<ctx|noctx>.json`.
- `src/schema.ts` is the model/code contract. The schema lives here, not in the prompt; the API enforces it.
- `src/grounding.ts`: a finding survives only if its file is in the diff and its line range touches a real hunk (`src/diff.ts` parser).
- `src/context.ts`: repo context beside the diff. Priority under budget: project rules > specs > full changed files > callers. Every block goes through `wrapUntrusted()` because repo files can be edited by the PR author; PR text in prompts is also wrapped as untrusted data.
- `src/agents.ts`: each agent is a Markdown file in `.reviewer/agents/`. Frontmatter (`name`, `model`, `fail_on: never|critical|warning|any`, `spec`) = settings, body = system prompt. Default model `deepseek/deepseek-v4.1-flash`. Agents run in parallel.
- `src/gate.ts`: deterministic verdict. Code counts blockers per agent's `fail_on`; the model never decides pass/fail.
- `src/github.ts`: minimal REST client on global fetch (no octokit).

Dependencies are deliberately minimal (only `zod` at runtime). Keep it that way.

`docs/` holds the slide decks (GitHub Pages); rebuild the workshop deck with `node docs/workshop/build.mjs`. `fixtures/quick-blog/repo/` and `test/fixtures/repo/` are recorded target-repo data, not part of this project's code.
