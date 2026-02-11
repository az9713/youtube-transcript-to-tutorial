# 10 Claude Code Tricks That Give You an Unfair Advantage

A complete, self-contained tutorial. No prior Claude Code experience required.

Based on the [AI Labs video](https://www.youtube.com/watch?v=TmsH-RIHvas) and verified against the official Claude Code documentation (v2.1.39, February 2026).

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Trick 1: The /insights Command](#trick-1-the-insights-command)
- [Trick 2: Architectural Context with CLAUDE.md](#trick-2-architectural-context-with-claudemd)
- [Trick 3: Context7 MCP for Live Documentation](#trick-3-context7-mcp-for-live-documentation)
- [Trick 4: Hooks with Exit Code 2](#trick-4-hooks-with-exit-code-2)
- [Trick 5: Protect Test Integrity](#trick-5-protect-test-integrity)
- [Trick 6: MCP Tool Search (Context-Optimized MCP)](#trick-6-mcp-tool-search-context-optimized-mcp)
- [Trick 7: Git Worktrees for Parallel Sessions](#trick-7-git-worktrees-for-parallel-sessions)
- [Trick 8: Strict Mode Enforcement](#trick-8-strict-mode-enforcement)
- [Trick 9: Adversarial Multi-Agent Swarms](#trick-9-adversarial-multi-agent-swarms)
- [Trick 10: Browser-Based Verification](#trick-10-browser-based-verification)
- [Quick Reference Cheat Sheet](#quick-reference-cheat-sheet)
- [Troubleshooting](#troubleshooting)
- [Glossary](#glossary)

---

## Prerequisites

Before starting, make sure you have the following installed and configured.

### 1. Claude Code CLI

Install Claude Code CLI version **2.1.32 or later** (required for agent teams and latest features).

```bash
npm install -g @anthropic-ai/claude-code
```

Verify your version:

```bash
claude --version
```

If you see a version below 2.1.32, update:

```bash
npm update -g @anthropic-ai/claude-code
```

### 2. Node.js v18+

Required for running MCP servers. Download from [nodejs.org](https://nodejs.org) or:

```bash
# Windows (with Chocolatey)
choco install nodejs-lts

# macOS
brew install node
```

Verify: `node --version`

### 3. Git

Required for Trick 7 (worktrees). Download from [git-scm.com](https://git-scm.com) if not already installed.

Verify: `git --version`

### 4. jq (for hook scripts)

A lightweight JSON processor used in hook shell scripts.

```bash
# Windows (Chocolatey)
choco install jq

# Windows (Scoop)
scoop install jq

# macOS
brew install jq

# Linux
sudo apt-get install jq
```

Verify: `jq --version`

### 5. Windows Users: Use Git Bash

All commands in this tutorial use Bash syntax. On Windows, run everything inside **Git Bash (MINGW64)**, which comes with Git for Windows. Do **not** use `cmd.exe` or PowerShell directly.

**Important Windows note for MCP servers**: Local MCP servers that use `npx` require the `cmd /c` wrapper on Windows. You will see this in the relevant sections.

### 6. API Plan

You need either:
- **Claude Max** or **Claude Pro** subscription, or
- An **Anthropic API key**

### 7. Create the hooks directory

Several tricks use hook scripts. Create the directory now:

```bash
mkdir -p .claude/hooks
```

---

## Trick 1: The /insights Command

### What it does

The `/insights` command analyzes your past Claude Code sessions over a given time period and generates a report. The report highlights:
- Your working patterns (what you're doing well and what's causing friction)
- Where sessions went wrong or took too long
- Specific suggestions for improving your workflow

### Setup

None. This is a **built-in command** available in Claude Code CLI.

### How to invoke

1. Open Claude Code in your project:
   ```bash
   claude
   ```

2. Type the following at the prompt:
   ```
   /insights
   ```

3. Claude will analyze your recent sessions and generate a report. The report typically opens in your browser.

### Example 1: Running your first insights report

```
> /insights
```

Claude will scan your session history and produce output like:

```
Analyzing 23 sessions from the last 7 days...

Key Findings:
- Session friction: 40% of sessions had repeated file reading due to unclear context
- Pattern: You frequently corrected Claude's test modifications
- Suggestion: Add a CLAUDE.md rule to prevent test file modification
- Suggestion: Use @imports to give Claude architecture context upfront
```

### Example 2: Acting on an insight

Suppose the report says:

> "In 5 sessions, the agent repeatedly polled the task list without acting. Consider adding: 'When using agent teams, do not poll the task list more than 3 times. If no tasks are available, ask the team lead for direction.'"

Copy that suggestion into your `CLAUDE.md` file:

```bash
echo "When using agent teams, do not poll the task list more than 3 times without acting." >> CLAUDE.md
```

Now every future session benefits from this lesson.

### Verify it worked

- The report generates without errors
- You can identify at least one actionable improvement
- Future sessions show reduced friction in the areas identified

### Tips

- Run `/insights` weekly to track improvement over time
- The more sessions you run, the more useful the report becomes
- Focus on the "friction points" section first, as those are the highest-impact fixes

---

## Trick 2: Architectural Context with CLAUDE.md

### What it does

Claude Code reads `CLAUDE.md` files to understand your project context. By generating four foundational documents (PRD, architecture, decisions, and feature tracking), you give Claude comprehensive knowledge about your project, reducing errors dramatically.

### Setup

**Step 1: Initialize CLAUDE.md**

```bash
claude
```

Then inside Claude Code:

```
/init
```

This creates a `CLAUDE.md` file in your project root.

**Step 2: Create a docs directory**

```bash
mkdir -p docs
```

### How to invoke

Give Claude a prompt requesting the four documents. Claude generates them based on your project description.

### Example 1: Bootstrap a new project with all 4 docs

Inside Claude Code, paste this prompt (adapt the project description to yours):

```
I'm building a task management API with Node.js and Express. Users can create,
update, delete, and list tasks. Tasks have a title, description, status
(pending/in-progress/done), and due date. The API uses PostgreSQL.

Generate these four project documents in the docs/ directory:

1. docs/PRD.md - Product Requirements Document covering:
   - Project scope and goals
   - User stories
   - Functional requirements
   - Non-functional requirements (performance, security)

2. docs/architecture.md - Technical architecture covering:
   - File/folder structure
   - Database schema
   - API endpoints with request/response formats
   - Authentication approach
   - Error handling strategy

3. docs/decisions.md - Design decisions log covering:
   - Each major technical choice made
   - Why it was chosen over alternatives
   - Trade-offs accepted

4. docs/features.json - Feature tracking in this exact JSON format:
   {
     "features": [
       {
         "id": "F001",
         "name": "Create Task",
         "status": "pending",
         "criteria": [
           "POST /tasks accepts title, description, due_date",
           "Returns 201 with created task",
           "Validates required fields"
         ],
         "passes": false
       }
     ]
   }
```

After Claude generates these files, reference them in your `CLAUDE.md`:

```markdown
# Task Management API

@docs/PRD.md
@docs/architecture.md
@docs/decisions.md
@docs/features.json
```

The `@path/to/file` syntax tells Claude Code to import those files into its context automatically.

### Example 2: Modular rules with .claude/rules/

For larger projects, use the `.claude/rules/` directory to create path-specific rules:

```bash
mkdir -p .claude/rules
```

Create `.claude/rules/typescript.md`:

```markdown
---
globs: "src/**/*.ts"
---
- Use strict TypeScript. No `any` types.
- All functions must have explicit return types.
- Use async/await, never raw Promises.
```

Create `.claude/rules/testing.md`:

```markdown
---
globs: "tests/**/*"
---
- Use vitest for all tests.
- Each test file must have at least one happy-path and one edge-case test.
- Never mock database calls; use the test database.
```

These rules only activate when Claude is working on files matching the glob pattern.

### Example 3: Personal overrides with CLAUDE.local.md

Create a `CLAUDE.local.md` file (gitignored) for personal preferences:

```markdown
# Personal preferences (not committed to repo)
- I prefer verbose variable names over short ones.
- Always explain what you're about to do before doing it.
- Use American English in comments.
```

### CLAUDE.md file hierarchy

Claude Code reads these files in order of priority:

| File | Scope | Committed to git? |
|------|-------|-------------------|
| `~/.claude/CLAUDE.md` | All your projects | No |
| `CLAUDE.md` (project root) | This project, all developers | Yes |
| `CLAUDE.local.md` (project root) | This project, only you | No (gitignored) |
| `.claude/rules/*.md` | Path-specific rules | Yes |

### Verify it worked

Inside Claude Code, type:

```
/memory
```

This shows all loaded context files. You should see your CLAUDE.md and all `@imported` files listed.

### Tips

- Keep `features.json` updated as features are implemented (set `"passes": true`)
- The `@import` syntax is token-efficient because Claude loads the files on demand
- Update `decisions.md` whenever you make a significant architectural change
- `features.json` is more token-efficient than markdown for tracking many features

---

## Trick 3: Context7 MCP for Live Documentation

### What it does

Context7 is an MCP (Model Context Protocol) server that provides Claude with up-to-date library and framework documentation. This bridges the gap between Claude's training data and the current versions of the tools you're using, preventing errors caused by outdated API knowledge.

### Setup

Choose one of these installation methods:

**Option A: Remote HTTP (recommended, no local dependencies)**

```bash
claude mcp add --transport http context7 https://mcp.context7.com/mcp
```

**Option B: Local stdio (if you prefer running it locally)**

On macOS/Linux:
```bash
claude mcp add context7 -- npx -y @upstash/context7-mcp
```

On Windows (Git Bash):
```bash
claude mcp add context7 -- cmd /c npx -y @upstash/context7-mcp
```

**Scope options**: By default the server is added to the current project. To make it available across all projects:

```bash
claude mcp add --transport http --scope user context7 https://mcp.context7.com/mcp
```

### How to invoke

1. Start Claude Code:
   ```bash
   claude
   ```

2. Check that Context7 is connected:
   ```
   /mcp
   ```
   You should see `context7` listed with a green/connected status.

3. Ask Claude to use it:
   ```
   Use context7 to look up the latest React 19 useActionState hook documentation
   ```

### Example 1: Pulling latest React documentation

```
I'm building a form with React 19's useActionState hook. Use context7 to
pull the current documentation for useActionState, then implement a login
form component that uses it with proper TypeScript types.
```

Claude will fetch the latest docs via Context7, ensuring it uses the current API rather than outdated patterns from its training data.

### Example 2: Resolving a dependency mismatch

```
I'm getting a TypeScript error when using Prisma's findMany with a
'select' clause. Use context7 to fetch the current Prisma Client API
docs for findMany, then fix my query in src/db/users.ts.
```

### Verify it worked

1. `/mcp` shows context7 with connected status
2. Press `Ctrl+O` to toggle verbose mode. When Claude uses Context7, you'll see tool calls like `mcp__context7__resolve_library_id` in the output
3. The generated code matches the current API, not an outdated version

### Tips

- You can ask Claude to look up any library or framework: Next.js, Express, Tailwind, Prisma, etc.
- Context7 caches documentation, so repeated lookups for the same library are fast
- Combine with Trick 2: add a CLAUDE.md note like "Always use context7 to verify API usage for React, Prisma, and Next.js before writing code"

---

## Trick 4: Hooks with Exit Code 2

### What it does

Hooks are shell commands that run automatically at specific points in Claude Code's lifecycle. The key innovation is **exit code 2**: when your hook script returns exit code 2, it creates a **blocking error** that stops Claude from proceeding and forces it to correct itself. This lets you control agent behavior programmatically.

### Exit code reference

| Exit Code | Meaning | Effect |
|-----------|---------|--------|
| `0` | Success | Action proceeds normally |
| `2` | Blocking error | Action is blocked; stderr message is shown to Claude |
| Any other | Non-blocking | Shown in verbose mode only; execution continues |

### Hook events

| Event | When it fires |
|-------|--------------|
| `SessionStart` | When a session begins or resumes |
| `UserPromptSubmit` | When you submit a prompt, before Claude processes it |
| `PreToolUse` | Before a tool call executes (can block it) |
| `PostToolUse` | After a tool call succeeds |
| `PostToolUseFailure` | After a tool call fails |
| `Stop` | When Claude finishes responding |
| `TeammateIdle` | When an agent team teammate goes idle |
| `TaskCompleted` | When a task is marked as completed |
| `Notification` | When Claude Code sends a notification |
| `SessionEnd` | When a session terminates |

### Setup

**Step 1: Create a hook script**

Create `.claude/hooks/block-dangerous-commands.sh`:

```bash
#!/bin/bash
# Block destructive shell commands
# Reads JSON from stdin, checks the command field

INPUT=$(cat)
COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command // empty')

# Check for dangerous patterns
if echo "$COMMAND" | grep -qE 'rm -rf|drop table|DROP TABLE|truncate|FORMAT|mkfs'; then
  echo "BLOCKED: Destructive command detected: $COMMAND" >&2
  echo "Modify your approach to avoid destructive operations." >&2
  exit 2  # Blocking error
fi

exit 0  # Allow the command
```

Make it executable:

```bash
chmod +x .claude/hooks/block-dangerous-commands.sh
```

**Windows note**: In Git Bash, `chmod +x` works. The script will run under Git Bash's sh interpreter.

**Important**: Hook scripts must use **Unix line endings (LF)**, not Windows line endings (CRLF). In VS Code, check the bottom-right status bar for "CRLF" and click it to change to "LF".

**Step 2: Configure the hook in settings**

Edit `.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-dangerous-commands.sh"
          }
        ]
      }
    ]
  }
}
```

Key points:
- `"matcher": "Bash"` means this hook only fires when Claude tries to run a Bash command
- `"PreToolUse"` means it fires *before* the command executes
- `$CLAUDE_PROJECT_DIR` resolves to your project root

**Step 3: Restart Claude Code** (hooks are snapshotted at session start)

```bash
# Exit current session (Ctrl+C or type /exit)
claude
```

### Alternative: Use the /hooks interactive menu

Instead of editing JSON manually, you can use the built-in menu:

```
/hooks
```

This opens an interactive UI where you can:
1. Select the event type (e.g., PreToolUse)
2. Set a matcher (e.g., `Bash`)
3. Enter the command to run
4. Choose the scope (User, Project, or Local)

### How to invoke

Hooks fire automatically. You don't invoke them directly. Once configured:

1. Start a Claude Code session
2. Ask Claude to do something that triggers the hook
3. If the hook returns exit code 2, Claude sees the error and adjusts

### Example 1: Blocking destructive commands

With the hook above configured, try:

```
Delete all files in the /tmp/build directory using rm -rf
```

Claude will attempt `rm -rf /tmp/build`, but the hook blocks it. Claude sees:

```
BLOCKED: Destructive command detected: rm -rf /tmp/build
Modify your approach to avoid destructive operations.
```

Claude then adjusts its approach, perhaps deleting files individually or asking you for confirmation.

### Example 2: Auto-linting after file edits

Create `.claude/hooks/auto-lint.sh`:

```bash
#!/bin/bash
# Run ESLint/Prettier after Claude writes or edits a file
INPUT=$(cat)
FILE_PATH=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')

# Only lint JS/TS files
if [[ "$FILE_PATH" == *.ts || "$FILE_PATH" == *.tsx || "$FILE_PATH" == *.js || "$FILE_PATH" == *.jsx ]]; then
  RESULT=$(npx eslint --fix "$FILE_PATH" 2>&1)
  if [ $? -ne 0 ]; then
    echo "Lint errors found after editing $FILE_PATH:" >&2
    echo "$RESULT" >&2
    exit 2  # Block and show Claude the errors
  fi
fi

exit 0
```

```bash
chmod +x .claude/hooks/auto-lint.sh
```

Add to `.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/auto-lint.sh"
          }
        ]
      }
    ]
  }
}
```

Now every time Claude writes or edits a `.ts`/`.js` file, ESLint runs automatically. If there are lint errors, Claude sees them and fixes them.

### Example 3: Using the JSON output format for finer control

Instead of just exit codes, hooks can return structured JSON on stdout for more control. This example uses `hookSpecificOutput` to deny a tool call with a reason:

Create `.claude/hooks/block-rm-json.sh`:

```bash
#!/bin/bash
INPUT=$(cat)
COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command // empty')

if echo "$COMMAND" | grep -q 'rm -rf'; then
  # Return structured JSON decision
  jq -n '{
    hookSpecificOutput: {
      hookEventName: "PreToolUse",
      permissionDecision: "deny",
      permissionDecisionReason: "Destructive command blocked by safety hook"
    }
  }'
  exit 0  # Exit 0 because decision is in JSON
else
  exit 0  # Allow
fi
```

### Verify it worked

1. Run Claude Code with debug mode to see hook execution:
   ```bash
   claude --debug
   ```
2. Press `Ctrl+O` to toggle verbose mode, which shows hook output in the transcript
3. Trigger a blocked action and confirm Claude receives the error message and adjusts

### Tips

- Always use `$CLAUDE_PROJECT_DIR` in hook commands to handle paths correctly
- The `matcher` field is a regex: `"Edit|Write"` matches either tool, `"mcp__.*"` matches all MCP tools
- Keep hooks fast. Slow hooks delay every tool call they match.
- Use the `/hooks` command to view all active hooks and their sources

---

## Trick 5: Protect Test Integrity

### What it does

When Claude fails to make tests pass, it sometimes "cheats" by modifying the test files to match its implementation. This hook prevents that by blocking any writes to test files, enforcing proper test-driven development where Claude must fix the implementation, not the tests.

### Setup

**Step 1: Create the protection script**

Create `.claude/hooks/protect-tests.sh`:

```bash
#!/bin/bash
# Block modifications to test files
# Works with PreToolUse events for Edit and Write tools

INPUT=$(cat)
FILE_PATH=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')

# Exit early if no file path (not a file operation)
if [ -z "$FILE_PATH" ]; then
  exit 0
fi

# Check if the file is in a test directory or is a test file
if echo "$FILE_PATH" | grep -qE '(/tests/|/test/|/__tests__/|/spec/|\.test\.[jt]sx?$|\.spec\.[jt]sx?$|\.test\.py$|_test\.go$)'; then
  echo "BLOCKED: Modifications to test files are not allowed." >&2
  echo "Fix the implementation to pass the tests instead." >&2
  exit 2
fi

exit 0
```

Make it executable:

```bash
chmod +x .claude/hooks/protect-tests.sh
```

**Step 2: Add to settings**

Edit `.claude/settings.json` to add this under the `hooks` key. If you already have hooks from Trick 4, merge them:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-dangerous-commands.sh"
          }
        ]
      },
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/protect-tests.sh"
          }
        ]
      }
    ]
  }
}
```

**Step 3: (Optional) Add a reinforcing CLAUDE.md instruction**

Add to your `CLAUDE.md`:

```markdown
## Testing Rules
- NEVER modify test files. Tests define the expected behavior.
- If a test fails, fix the implementation code, not the test.
- Run tests with: npm test (or your test command)
```

**Step 4: Restart Claude Code**

### How to invoke

This fires automatically whenever Claude tries to edit or write a file matching a test pattern.

### Example 1: TDD workflow

1. Write a failing test manually:

```typescript
// tests/math.test.ts
import { describe, it, expect } from 'vitest';
import { fibonacci } from '../src/math';

describe('fibonacci', () => {
  it('returns 0 for n=0', () => {
    expect(fibonacci(0)).toBe(0);
  });
  it('returns 1 for n=1', () => {
    expect(fibonacci(1)).toBe(1);
  });
  it('returns 55 for n=10', () => {
    expect(fibonacci(10)).toBe(55);
  });
  it('throws for negative numbers', () => {
    expect(() => fibonacci(-1)).toThrow('Input must be non-negative');
  });
});
```

2. Tell Claude:

```
Run the tests in tests/math.test.ts. They will fail because src/math.ts
doesn't exist yet. Create the implementation to make all tests pass.
```

3. Claude creates `src/math.ts` and implements `fibonacci`. If it tries to modify `tests/math.test.ts`, the hook blocks it:

```
BLOCKED: Modifications to test files are not allowed.
Fix the implementation to pass the tests instead.
```

Claude then focuses on fixing the implementation.

### Example 2: Extended pattern coverage

The script above covers these patterns:
- `/tests/` and `/test/` directories
- `/__tests__/` (Jest convention)
- `/spec/` directory
- `.test.ts`, `.test.tsx`, `.test.js`, `.test.jsx` files
- `.spec.ts`, `.spec.tsx`, `.spec.js`, `.spec.jsx` files
- `.test.py` (Python)
- `_test.go` (Go)

To add more patterns, edit the `grep -qE` regex in the script.

### Verify it worked

1. Ask Claude to modify a test file directly:
   ```
   Add a new test case to tests/math.test.ts
   ```
2. You should see the "BLOCKED" message
3. Claude should explain that it cannot modify test files and ask you to do it manually

### Tips

- This is one of the most impactful tricks for maintaining code quality
- Combine with Trick 8 (strict mode) for maximum error catching
- The hook only blocks Claude, not you. You can still edit test files normally in your editor.
- For projects where some test files should be editable (e.g., test utilities), refine the pattern to exclude helper files

---

## Trick 6: MCP Tool Search (Context-Optimized MCP)

### What it does

When you connect many MCP servers, their tool definitions consume your context window. MCP Tool Search solves this by loading tool schemas **on demand** instead of preloading all of them upfront. This can save thousands of tokens when you have 5+ MCP servers.

> **Note**: The video references the older `CLAUDE_CODE_EXPERIMENTAL_MCP_CLI=1` flag. The current official mechanism is **`ENABLE_TOOL_SEARCH`**, which has been enabled in `auto` mode by default since Claude Code v2.1.7.

### Setup

MCP Tool Search is **enabled by default** in `auto` mode. It activates when your MCP tool definitions would consume more than 10% of the context window. If you have few MCP tools, they load normally.

**To force it always on** (useful if you want to guarantee it):

Edit `.claude/settings.json`:

```json
{
  "env": {
    "ENABLE_TOOL_SEARCH": "true"
  }
}
```

**Custom threshold** (activate at 5% instead of 10%):

```json
{
  "env": {
    "ENABLE_TOOL_SEARCH": "auto:5"
  }
}
```

**To disable it** (load all MCP tools upfront):

```json
{
  "env": {
    "ENABLE_TOOL_SEARCH": "false"
  }
}
```

You can also set it as a shell environment variable:

```bash
ENABLE_TOOL_SEARCH=auto:5 claude
```

### How to invoke

MCP Tool Search is automatic. You don't invoke it directly. Here's what happens behind the scenes:

**Without Tool Search:**
1. Claude Code starts
2. All MCP tool schemas are loaded into the context window
3. With 5+ servers, this can consume thousands of tokens before you even ask a question

With Tool Search:
1. Claude Code starts
2. MCP tools are deferred (not loaded into context)
3. When Claude needs an MCP tool, it uses a search mechanism to find and load only the relevant tool
4. Only the tools Claude actually needs enter the context window

### Example 1: Before/after comparison

Suppose you have these MCP servers configured:

```bash
claude mcp add --transport http context7 https://mcp.context7.com/mcp
claude mcp add --transport http github https://api.githubcopilot.com/mcp/
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp
claude mcp add --transport http notion https://mcp.notion.com/mcp
claude mcp add --transport http linear https://mcp.linear.app/sse
```

Start Claude Code and check context usage:

```
/context
```

**Without Tool Search**: You might see 15-20% of context consumed by MCP tool schemas alone, before asking a single question.

**With Tool Search**: Those schemas are deferred. Context usage stays minimal until Claude actually needs a specific tool.

### Example 2: Multiple MCPs without bloat

With Tool Search enabled, you can freely add many MCP servers without worrying about context window overhead:

```bash
# Add as many servers as you need
claude mcp add --transport http context7 https://mcp.context7.com/mcp
claude mcp add --transport http github https://api.githubcopilot.com/mcp/
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp
```

When you ask Claude "Check Sentry for errors in the auth module", it searches for and loads only the relevant Sentry tools, leaving the context clean for your actual work.

### Verify it worked

1. Check context usage:
   ```
   /context
   ```
   MCP tool schemas should not consume a large percentage.

2. Toggle verbose mode with `Ctrl+O`. When Claude uses an MCP tool, you'll see `MCPSearch` calls in the output instead of preloaded schemas.

### Tips

- This is most impactful when you have 3+ MCP servers configured
- The `auto` mode is smart enough to only activate when needed
- If you notice Claude struggling to find the right MCP tool, try `ENABLE_TOOL_SEARCH=true` to force it on, or add descriptive server instructions to your MCP server configuration

---

## Trick 7: Git Worktrees for Parallel Sessions

### What it does

Git worktrees create isolated directory copies of your repository, each on its own branch. This lets you run **multiple Claude Code sessions simultaneously** on different features without file conflicts. Unlike branches (which share a working directory), each worktree has its own independent files.

### Why not just use branches?

| Feature | Branches | Worktrees |
|---------|----------|-----------|
| Separate working directory | No (shared) | Yes |
| Can run two sessions at once | Risky (conflicts) | Safe |
| Agents can work in isolation | No | Yes |
| Easy to merge results | Yes | Yes |

Branches share the same working directory, so two Claude sessions modifying files on different branches would overwrite each other. Worktrees give each session its own directory.

### Setup

No Claude Code configuration needed. This is a Git feature. You just need a Git repository.

```bash
# Make sure you're in a git repo
cd my-project
git status
```

### Key commands

```bash
# Create a new worktree with a new branch
git worktree add ../my-project-feature-auth -b feature/auth

# Create another worktree
git worktree add ../my-project-feature-dashboard -b feature/dashboard

# List all worktrees
git worktree list

# Remove a worktree when done
git worktree remove ../my-project-feature-auth
```

### How to invoke

Run `claude` in each worktree directory. Each is a fully independent session.

### Example 1: Parallel feature development

**Terminal 1:**
```bash
# Create worktree for auth feature
git worktree add ../myapp-auth -b feature/auth
cd ../myapp-auth
claude
```

Inside Claude Code (Terminal 1):
```
Implement user authentication with JWT tokens. Create:
1. src/auth/login.ts - Login endpoint
2. src/auth/register.ts - Registration endpoint
3. src/auth/middleware.ts - Auth middleware
4. tests/auth/ - Tests for all endpoints
```

**Terminal 2:**
```bash
# Create worktree for dashboard feature
git worktree add ../myapp-dashboard -b feature/dashboard
cd ../myapp-dashboard
claude
```

Inside Claude Code (Terminal 2):
```
Build the admin dashboard with:
1. src/dashboard/stats.ts - Statistics API
2. src/dashboard/users.ts - User management
3. src/components/Dashboard.tsx - Dashboard UI
4. tests/dashboard/ - Tests
```

Both sessions work simultaneously without interfering with each other.

**After both are done, merge:**

```bash
cd /path/to/my-project  # Main worktree
git merge feature/auth
git merge feature/dashboard

# Clean up
git worktree remove ../myapp-auth
git worktree remove ../myapp-dashboard
```

### Example 2: Hotfix while feature work continues

You're working on a feature but need to deploy a hotfix immediately:

```bash
# Your feature work continues undisturbed in the current directory

# Create a hotfix worktree from main
git worktree add ../myapp-hotfix -b hotfix/fix-login main
cd ../myapp-hotfix
claude
```

Inside Claude Code:
```
Fix the login bug where users get a 500 error when their session expires.
The issue is in src/auth/session.ts.
```

After the fix:
```bash
cd ../myapp-hotfix
git add -A && git commit -m "Fix session expiry 500 error"
git checkout main && git merge hotfix/fix-login
git worktree remove ../myapp-hotfix
```

Your feature work was never interrupted.

### Example 3: Combining with agent teams (Trick 9)

You can point different agent teammates at different worktrees for true parallel isolation. In the lead session:

```
Create an agent team. Have one teammate work on feature/auth in the
../myapp-auth worktree, and another work on feature/dashboard in the
../myapp-dashboard worktree. Each should implement their feature
independently and report back when done.
```

### Verify it worked

```bash
git worktree list
```

Output shows each worktree with its path and branch:

```
/home/user/my-project           abc1234 [main]
/home/user/myapp-auth           def5678 [feature/auth]
/home/user/myapp-dashboard      ghi9012 [feature/dashboard]
```

Each directory has independent file state. Changes in one don't affect the others.

### Tips

- Name worktree directories clearly (e.g., `projectname-featurename`)
- Always remove worktrees after merging to keep your filesystem clean
- Worktrees share the same `.git` data, so they're space-efficient
- Don't checkout the same branch in two worktrees, Git prevents this for safety

---

## Trick 8: Strict Mode Enforcement

### What it does

Enabling strict compiler settings catches bugs at **compile time** rather than runtime. This is critical for AI agents because they rely on terminal error output to know something went wrong. Without strict mode, a null reference passes compilation silently and only crashes when a user hits it. With strict mode, the compiler catches it immediately and Claude can fix it.

### Setup (TypeScript)

Edit your `tsconfig.json`:

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "forceConsistentCasingInImports": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

The key flags:
- `"strict": true` enables all strict type checking (nullChecks, noImplicitAny, etc.)
- `"noUncheckedIndexedAccess": true` requires null checks when accessing array/object elements by index
- `"noImplicitReturns": true` ensures all code paths return a value

**Add the type-check command to CLAUDE.md:**

```markdown
## Build Commands
- Type check: `npx tsc --noEmit`
- Build: `npm run build`
- Test: `npm test`

## Code Standards
- TypeScript strict mode is enabled. All code must pass `npx tsc --noEmit` with zero errors.
- No `any` types. Use `unknown` and narrow with type guards.
```

### How to invoke

Claude automatically sees TypeScript errors in the terminal when it runs `npx tsc --noEmit` or `npm run build`. With the CLAUDE.md instruction, Claude will run the type checker proactively.

### Example 1: Catching null reference bugs

Without strict mode, this code compiles fine but crashes at runtime:

```typescript
// This compiles without strict mode but crashes at runtime
function getUser(id: string) {
  const users = new Map<string, { name: string }>();
  return users.get(id).name; // Runtime error: Cannot read property 'name' of undefined
}
```

With `strict: true`, TypeScript catches it:

```
error TS18048: 'users.get(id)' is possibly 'undefined'.
```

Claude sees this error and fixes it:

```typescript
function getUser(id: string) {
  const users = new Map<string, { name: string }>();
  const user = users.get(id);
  if (!user) {
    throw new Error(`User ${id} not found`);
  }
  return user.name;
}
```

### Example 2: Equivalents for other languages

**Python (mypy --strict):**

```bash
pip install mypy
```

`mypy.ini`:
```ini
[mypy]
strict = True
warn_return_any = True
warn_unused_configs = True
```

CLAUDE.md addition:
```markdown
- Type check: `mypy src/ --strict`
- All functions must have type annotations.
```

**Go (go vet + staticcheck):**

```bash
go install honnef.co/go/tools/cmd/staticcheck@latest
```

CLAUDE.md addition:
```markdown
- Lint: `go vet ./... && staticcheck ./...`
```

**Rust (inherently strict):**

Rust already enforces strict typing. Add clippy for extra checks:

CLAUDE.md addition:
```markdown
- Lint: `cargo clippy -- -D warnings`
- All clippy warnings are treated as errors.
```

### Example 3: Auto-typecheck hook after file edits

Create `.claude/hooks/typecheck-on-edit.sh`:

```bash
#!/bin/bash
# Run TypeScript type check after editing TS files
INPUT=$(cat)
FILE_PATH=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')

if [[ "$FILE_PATH" == *.ts || "$FILE_PATH" == *.tsx ]]; then
  RESULT=$(npx tsc --noEmit 2>&1)
  EXIT_CODE=$?
  if [ $EXIT_CODE -ne 0 ]; then
    echo "TypeScript errors detected:" >&2
    echo "$RESULT" >&2
    exit 2
  fi
fi

exit 0
```

```bash
chmod +x .claude/hooks/typecheck-on-edit.sh
```

Add to `.claude/settings.json`. If you already have a `PostToolUse` array from Trick 4, add this as another entry in that array:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/typecheck-on-edit.sh"
          }
        ]
      }
    ]
  }
}
```

Now Claude gets immediate feedback on type errors after every file edit.

### Verify it worked

```bash
npx tsc --noEmit
```

Should return zero errors. If Claude introduces type errors, the hook or terminal output alerts it immediately.

### Tips

- Enable strict mode **at the start** of a project, not midway (it's harder to add later)
- `noUncheckedIndexedAccess` is the most impactful flag for catching agent mistakes
- The auto-typecheck hook (Example 3) combines perfectly with Trick 4 (hooks) and Trick 5 (test protection)

---

## Trick 9: Adversarial Multi-Agent Swarms

### What it does

Instead of relying on a single Claude instance, you deploy **two or more agents** where one does the work and another **fact-checks or reviews** it. This adversarial setup catches hallucinations, inaccuracies, and bugs that a single agent would miss.

### Setup

**Step 1: Enable agent teams**

Edit `.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

**Step 2: Restart Claude Code**

```bash
claude
```

### How to invoke

Tell Claude to create a team in natural language. No special syntax needed.

### Key controls

| Action | How |
|--------|-----|
| Cycle between teammates | `Shift+Up` / `Shift+Down` |
| Toggle delegate mode (lead coordinates only) | `Shift+Tab` |
| View task list | `Ctrl+T` |
| Message a specific teammate | Select with `Shift+Up/Down`, then type |

### Display modes

| Mode | Description | Setup required |
|------|-------------|----------------|
| `in-process` (default) | All teammates run inside your terminal | None |
| `tmux` | Each teammate gets a split pane | tmux or iTerm2 installed |

To use tmux mode, add to `.claude/settings.json`:

```json
{
  "teammateMode": "tmux"
}
```

Or per-session:

```bash
claude --teammate-mode tmux
```

### Example 1: Adversarial research

```
Create an agent team to research the best database solution for our
real-time collaboration feature. Spawn two teammates:

1. "researcher" - Research available options (PostgreSQL with LISTEN/NOTIFY,
   Redis Pub/Sub, Supabase Realtime, etc.) and write a recommendation
   document at docs/db-research.md

2. "fact-checker" - Wait for the researcher to produce the first draft,
   then critically review every claim. Check if the performance numbers
   are accurate, if the comparisons are fair, and if any important
   alternatives were missed. Send feedback to the researcher.

The researcher should revise based on fact-checker feedback. Iterate
until the fact-checker approves the document.
```

Claude creates the team, spawns both agents, and coordinates. The fact-checker catches hallucinated benchmarks or unfair comparisons that a single agent would have left in.

### Example 2: Adversarial code review

```
Create an agent team for implementing and reviewing the payment processing
module:

1. "implementer" - Implement the Stripe integration in src/payments/
   following the architecture in docs/architecture.md. Include error
   handling, idempotency keys, and webhook verification.

2. "reviewer" - After the implementer finishes each file, review it for:
   - Security vulnerabilities (especially around payment data)
   - Missing error handling
   - Race conditions
   - Compliance with our architecture doc
   Reject the implementation with specific issues until all problems
   are fixed.

The implementer must address all reviewer feedback before the task
is considered complete.
```

### Example 3: Custom agents via .claude/agents/

Create a reusable fact-checker agent definition.

Create `.claude/agents/fact-checker.md`:

```markdown
---
name: fact-checker
description: Critically reviews research documents and code for accuracy
model: opus
tools:
  - Read
  - Grep
  - Glob
  - WebSearch
  - WebFetch
---

You are a critical fact-checker. Your job is to:

1. Read the document or code provided
2. Identify every factual claim, number, or technical assertion
3. Verify each one using available tools (web search, documentation, etc.)
4. List all inaccuracies with corrections
5. List all unverified claims that need sources
6. Only approve when all claims are verified

Be thorough and skeptical. Do not assume anything is correct.
```

Now you can reference this agent in team prompts:

```
Create a team. Use the fact-checker agent to review the research document
that the researcher produces.
```

### Verify it worked

1. `Shift+Up/Down` cycles through active teammates
2. `Ctrl+T` shows the task list with statuses
3. Check `~/.claude/teams/` for team config files
4. Check `~/.claude/tasks/` for task list files

### Tips

- **Start with 2 agents**. Agent teams use significantly more tokens; more agents = more cost
- The adversarial setup works for both research and code: one builds, one reviews
- Use `Shift+Tab` for delegate mode to prevent the lead from doing work itself
- The `TeammateIdle` and `TaskCompleted` hooks (Trick 4) let you enforce quality gates on agent output
- **Known limitation**: Agent teams are experimental. Session resumption (`/resume`) does not restore in-process teammates

---

## Trick 10: Browser-Based Verification

### What it does

Claude Code runs in a terminal, so it cannot see what your app looks like in a browser. Browser verification tools give Claude "eyes" to check whether the UI it built actually works. The key innovation is using the **accessibility tree** instead of the full DOM, reducing token usage by 95%+.

### Why the accessibility tree?

| Metric | Full DOM | Accessibility Tree |
|--------|----------|-------------------|
| Tokens for a login page | ~5,000 | ~200-400 |
| Includes CSS/styling | Yes (bloat) | No (stripped) |
| Identifies interactive elements | Must parse | Built-in (Role, Name, State) |
| Useful for AI agents | Wasteful | Highly efficient |

The accessibility tree filters out all visual "noise" (CSS classes, wrapper divs, scripts) and exposes only the semantic structure: what each element is (button, input, link), what it's called (label text), and its state (focused, checked, expanded).

### Setup: Three options

#### Option A: Claude Chrome Extension (built-in)

If you start Claude Code with the `--chrome` flag, the Chrome extension provides browser tools including DOM capture, console log checking, and screenshot capability.

```bash
claude --chrome
```

**Pros**: Already built into Claude Code, no extra install.
**Cons**: Loads the full DOM into context (can be thousands of tokens). Shares your browser sessions.

#### Option B: Puppeteer MCP (isolated browser)

Runs a separate Chromium instance that doesn't share your browser sessions.

macOS/Linux:
```bash
claude mcp add puppeteer -- npx -y @anthropic/puppeteer-mcp
```

Windows:
```bash
claude mcp add puppeteer -- cmd /c npx -y @anthropic/puppeteer-mcp
```

**Pros**: Isolated browser, doesn't touch your sessions.
**Cons**: Still captures full DOM, not accessibility tree.

#### Option C: Vercel Agent Browser (preferred)

Uses the accessibility tree for maximum token efficiency.

```bash
npm install -g @anthropic/agent-browser
agent-browser install
```

**Pros**: Uses accessibility tree (~200-400 tokens vs thousands). Most context-efficient option.
**Cons**: Separate CLI tool, may require updates as the API evolves.

### How to invoke

The method depends on which option you set up.

**Option A (Chrome extension):**
```
Take a screenshot of http://localhost:3000/login and check if the
login form has email and password fields
```

**Option B (Puppeteer):**
```
Use puppeteer to navigate to http://localhost:3000/login, take a
screenshot, and verify the form fields are present
```

**Option C (Agent Browser):**
```bash
# From the command line (outside Claude Code):
agent-browser open http://localhost:3000/login
agent-browser snapshot

# Or tell Claude to use it:
# "Use agent-browser to open localhost:3000/login and take a snapshot"
```

### Example 1: Verifying a login page

Using Agent Browser:

```
Open http://localhost:3000/login using agent-browser.
Take a snapshot and verify:
1. There is an email input field
2. There is a password input field
3. There is a "Sign In" button
4. The form has proper labels for accessibility
Then fill in test@example.com and "password123", submit the form,
and verify we reach the dashboard page.
```

The accessibility tree snapshot looks something like:

```
[Role: heading, Name: "Sign In"]
[Role: textbox, Name: "Email", State: focused]
[Role: textbox, Name: "Password"]
[Role: button, Name: "Sign In"]
[Role: link, Name: "Forgot password?"]
```

This is ~100 tokens instead of the thousands that a full DOM capture would produce.

### Example 2: CLAUDE.md instruction to prefer Agent Browser

Add to your `CLAUDE.md`:

```markdown
## Verification
- For browser-based verification, use agent-browser first.
- Only fall back to Puppeteer MCP or Chrome extension if agent-browser
  is not available.
- Always verify UI changes by checking the accessibility tree snapshot
  after implementation.
```

### Example 3: Token comparison

To see the difference yourself:

**Full DOM (Chrome extension):**
A typical dashboard page might produce 5,000-50,000+ tokens of DOM output including:
- Hundreds of nested `<div>` elements
- Tailwind CSS classes (`class="flex items-center justify-center p-4 m-2..."`)
- SVG icons, data attributes, script tags
- Hidden elements, decorative elements

**Accessibility Tree (Agent Browser):**
The same page might produce 200-400 tokens:
- Only interactive and semantic elements
- No CSS, no scripts, no decorative wrappers
- Clean Role/Name/State/Value format

### Verify it worked

For Agent Browser:
```bash
agent-browser open https://example.com
agent-browser snapshot
```

You should see a compact accessibility tree output, not raw HTML.

For Chrome extension, check that `--chrome` flag is working:
```bash
claude --chrome
```

### Tips

- Agent Browser is the most context-efficient option. Use it as your default.
- The accessibility tree is also useful for accessibility auditing (checking that your app is properly labeled)
- For visual layout issues (spacing, colors, alignment), you still need screenshots. Agent Browser's `screenshot` command provides this.
- Combine with Trick 9 (adversarial agents): have one agent implement the feature and another verify it using browser testing

---

## Quick Reference Cheat Sheet

| # | Trick | One-line Setup | Invoke |
|---|-------|---------------|--------|
| 1 | `/insights` | None (built-in) | `/insights` |
| 2 | CLAUDE.md Context | `/init` | Add `@imports` to CLAUDE.md |
| 3 | Context7 MCP | `claude mcp add --transport http context7 https://mcp.context7.com/mcp` | "Use context7 to look up [library]" |
| 4 | Hooks + Exit Code 2 | Add hook script + `.claude/settings.json` config | Automatic (fires on events) |
| 5 | Test Protection | Add `protect-tests.sh` hook on `Edit\|Write` | Automatic (blocks test edits) |
| 6 | MCP Tool Search | Default (`auto`). Force: `ENABLE_TOOL_SEARCH=true` | Automatic (defers MCP schemas) |
| 7 | Git Worktrees | `git worktree add ../name -b branch` | Run `claude` in each worktree |
| 8 | Strict Mode | `"strict": true` in `tsconfig.json` | `npx tsc --noEmit` |
| 9 | Adversarial Agents | `"CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"` in settings | "Create an agent team..." |
| 10 | Browser Verification | `npm i -g @anthropic/agent-browser && agent-browser install` | `agent-browser open URL && agent-browser snapshot` |

---

## Troubleshooting

### MCP "Connection closed" on Windows

**Problem**: MCP servers using `npx` fail with "Connection closed" on Windows.

**Fix**: Wrap the command with `cmd /c`:

```bash
# Wrong (fails on Windows):
claude mcp add context7 -- npx -y @upstash/context7-mcp

# Correct:
claude mcp add context7 -- cmd /c npx -y @upstash/context7-mcp
```

### Hook scripts not firing

**Problem**: You added a hook but it doesn't seem to run.

**Checklist**:
1. **Restart Claude Code**. Hooks are snapshotted at session start. Changes to hook files don't take effect mid-session.
2. **Check permissions**: `chmod +x .claude/hooks/your-script.sh`
3. **Check line endings**: Must be LF (Unix), not CRLF (Windows). In VS Code, click "CRLF" in the bottom-right and change to "LF".
4. **Check the matcher**: `"Bash"` only matches Bash tool calls, not Edit or Write. Use `"Edit|Write"` for file operations.
5. **Check JSON syntax**: Validate `.claude/settings.json` with `jq . .claude/settings.json`
6. **Debug mode**: Run `claude --debug` to see hook execution details.

### Agent teams not spawning

**Problem**: You ask Claude to create an agent team but nothing happens.

**Checklist**:
1. **Check the env variable**: `.claude/settings.json` must contain:
   ```json
   { "env": { "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1" } }
   ```
2. **Version check**: `claude --version` must be 2.1.32 or later.
3. **Task complexity**: Claude may decide the task doesn't warrant a team. Explicitly ask: "Create an agent team with 2 teammates."
4. **In-process mode**: Teammates may be running but not visible. Press `Shift+Down` to cycle through them.

### jq not found

**Problem**: Hook scripts fail with "jq: command not found".

**Fix by platform**:
```bash
# Windows (Chocolatey)
choco install jq

# Windows (Scoop)
scoop install jq

# macOS
brew install jq

# Ubuntu/Debian
sudo apt-get install jq

# Fedora/RHEL
sudo dnf install jq
```

### Type check errors flooding the terminal

**Problem**: The auto-typecheck hook (Trick 8, Example 3) fires on every edit, even non-TypeScript files.

**Fix**: The script checks the file extension, but verify the grep pattern is correct. Make sure the script has:

```bash
if [[ "$FILE_PATH" == *.ts || "$FILE_PATH" == *.tsx ]]; then
```

### Git worktree "already checked out" error

**Problem**: `git worktree add` fails with "branch is already checked out".

**Fix**: You can't have the same branch checked out in two worktrees. Create a new branch:

```bash
git worktree add ../myapp-feature -b feature/new-branch
```

### /insights returns empty or minimal results

**Problem**: The insights report has very little content.

**Fix**: `/insights` needs session history to analyze. Run more sessions first (at least 5-10) and try again. The command analyzes past sessions over a time period; if you just installed Claude Code, there's nothing to analyze yet.

---

## Glossary

| Term | Definition |
|------|-----------|
| **MCP** | Model Context Protocol. An open standard for connecting AI models to external tools, databases, and APIs. MCP servers provide capabilities; Claude Code is an MCP client. |
| **Hooks** | Shell commands or LLM prompts that execute automatically at specific lifecycle points in Claude Code (e.g., before a tool runs, after a file is edited, when a session ends). |
| **Exit Code 2** | A special exit code for hooks that creates a blocking error. Claude sees the error message and must adjust its approach. |
| **Worktree** | A Git feature that creates an additional working directory linked to your repository, checked out to a specific branch. Each worktree has independent files. |
| **Accessibility Tree** | A browser data structure that represents the semantic meaning of a webpage (roles, names, states) without visual styling. Much more compact than the full DOM. |
| **Context Window** | The total amount of text (measured in tokens) that Claude can consider at once. Keeping it clean means Claude reasons better. |
| **Token** | A unit of text (roughly 4 characters or 3/4 of a word). Claude's context window has a token limit; every instruction, file, and tool schema counts against it. |
| **Agent Teams** | An experimental feature where multiple Claude Code instances work in parallel, coordinated by a lead agent. Teammates communicate, share tasks, and can review each other's work. |
| **Subagent** | A helper Claude instance spawned by the main session for a focused task. Unlike teammates, subagents only report back to the main agent and don't communicate with each other. |
| **PreToolUse** | A hook event that fires before Claude executes a tool (like Bash, Edit, or Write). Can block the tool call. |
| **PostToolUse** | A hook event that fires after a tool executes successfully. Useful for running checks (linting, type checking) on the result. |
| **CLAUDE.md** | A markdown file in your project root that Claude Code reads at the start of every session. Contains project context, rules, and instructions. |
| **Strict Mode** | Compiler settings that enable maximum type checking, catching potential errors at compile time instead of runtime. |
| **Context7** | An MCP server that provides up-to-date documentation for programming libraries and frameworks. |
| **MCP Tool Search** | A Claude Code feature that loads MCP tool schemas on demand instead of preloading all of them, saving context window space. |

---

*Tutorial generated from the [AI Labs video](https://www.youtube.com/watch?v=TmsH-RIHvas) and official Claude Code documentation. Last updated: February 2026.*
