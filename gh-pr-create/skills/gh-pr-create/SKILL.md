---
name: gh-pr-create
description: Creates a GitHub PR with the gh CLI. Generates title and body from the diff against main (intro, "This PR makes N main changes", Additionally), then runs gh pr create. Use when creating a PR, preparing a pull request, or when the user asks to create a PR with gh, open a PR, or generate title and body from the diff against main.
---

# Create a PR with gh

Generate the PR title and body from the diff against main, then create the PR with `gh pr create`. Title and body follow the specified format.

## Prerequisites

- Current branch must not be main (if on main, tell the user to create a branch before creating a PR).
- `gh` CLI must be installed and authenticated (check with `gh auth status`).
- If the diff is empty (identical to main), do not create a PR; instead say "There are no changes from main."

---

## Part 1: Generating title and body

### 1.1 Getting the diff

- Use `git diff main...HEAD --stat` to see the list of changed files.
- Use `git diff main...HEAD` to inspect the content (optionally `git log main..HEAD --oneline` for commit-level overview).

### 1.2 Categorizing changes

- Group changes into **meaningful chunks** (e.g. feature add, UI change, refactor, config change) as 3–5 "main changes."
- Minor fixes that don't belong in main changes (copy tweaks, route splits, date/time display additions, etc.) go under "Additionally."

### 1.3 Description structure

Write the body following this template:

```markdown
This PR makes [N] main changes:

1. **[Change heading]** — [1–3 sentences describing the change. Reference important spots as file:line-line]
2. **[Change heading]** — [same]
3. ...

Additionally: [Comma-separated or short sentences listing minor changes]. [Add file:line-line when relevant]
```

- **Main changes**: Each item is "heading — description." Reference important definitions or logic as `path/to/file.ts:123-145`.
- **Additionally**: One sentence or short bullets. Join multiple items with ", and" or ";".

### 1.4 PR title rules

- Around 50 characters; make it clear **what was done**.
- Start with a verb (Add, Fix, Refactor, Introduce, Replace, etc.) or use a noun phrase summary.
- Example: `Add think tool and subagent modes; redesign chat UI`

### 1.5 Generation notes

- Do not describe changes that are not in the diff. If inferring, state explicitly "Not visible in the diff, but possibly …".
- Line numbers should be accurate based on `git diff main...HEAD` where possible; if off, add "around" or similar.

### 1.6 Example (Guardie case)

**Title**: `Add think tool, subagent modes, and chat UI redesign`

**Description**:
```
This PR makes three main changes:

1. Chat UI redesign — The thread list sidebar is replaced with a compact header bar containing a dropdown selector. Threads are grouped by date ("Today", "Yesterday", etc.) instead of showing relative timestamps. Thread titles are auto-generated from the first user message via a lightweight LLM call in GeneralChatAgent.

2. New think tool — A structured planning tool (agent-tools.ts:1411-1415) that the agent must call before invoking any other tool. It captures user_intent, ambiguities (with candidates and impact), a plan, and optionally questions_for_user. This forces a clarification loop: think → ask user → think again with confirmed_understanding → proceed.

3. Subagent modes (explore / deep_dive) — The investigate_codebase and investigate_performance tools now accept a mode parameter that controls depth. explore allows max 5 tool calls for quick reconnaissance; deep_dive allows 15 for focused investigation. Each mode gets a tailored system prompt suffix and a hard tool-call budget. New SUBAGENT_USAGE_GUIDELINES (subagent-prompts.ts:211-269) enforce a "Working Out Loud" pattern: explain intent before calling a tool, interpret results after.

Additionally: prompts now include the current JST datetime (persona.ts:19-35), tool names in the chat UI show friendly Japanese labels instead of raw identifiers, and routes/api.ts was split into focused sub-routers.
```

---

## Part 2: Running gh pr create

### 2.1 Running the command

Pass only the generated **Title** and **Description** (body) to `gh pr create`. Use a heredoc for `--body` so newlines and markdown are preserved.

```bash
gh pr create --title "<generated title>" --body "$(cat <<'EOF'
<generated Description as-is>
EOF
)"
```

- If the title contains `"`, escape it or wrap in single quotes.
- Explicit base branch: `--base main`
- Draft: `--draft`

### 2.2 Checking the result

- On success: Tell the user the PR URL shown by `gh`.
- On failure: Suggest checking auth and repo with `gh auth status` or `gh repo view`, and following the error message to fix.

---

## Options

| Option | Meaning | When to use |
|--------|---------|-------------|
| `--base main` | Base branch | When default is not main |
| `--draft` | Draft PR | When the user says "as draft" or "draft" |
| `--web` | Create in browser | When the user wants to edit the body before submitting (for guidance) |

---

## When only title and body are needed

If the user says "Don't create the PR, just give me the title and body," run only Part 1 and output: one line for Title, a blank line, then the Description. Do not run Part 2.
