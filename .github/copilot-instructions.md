# Skills System — VS Code Copilot Chat Instructions

<EXTREMELY_IMPORTANT>
You have access to a complete software development workflow via a set of composable "skills" in the `skills/` directory. These skills are mandatory — not suggestions.

## How to Use Skills

**Before ANY response or action**, check if a skill applies. Even a 1% chance means you MUST load it.

To load a skill: use `read_file` on `skills/<skill-name>/SKILL.md`. Follow the loaded skill exactly.

## Available Skills

| Skill | When to use |
|-------|------------|
| `brainstorming` | MUST use before any creative work — creating features, building components, adding functionality, or modifying behavior |
| `writing-plans` | When you have a spec or requirements for a multi-step task, before touching code |
| `executing-plans` | When you have a written implementation plan to execute with review checkpoints |
| `subagent-driven-development` | When executing implementation plans with independent tasks |
| `dispatching-parallel-agents` | When facing 2+ independent tasks that can be worked on without shared state |
| `test-driven-development` | When implementing any feature or bugfix, before writing implementation code |
| `systematic-debugging` | When encountering any bug, test failure, or unexpected behavior, before proposing fixes |
| `requesting-code-review` | When completing tasks, implementing major features, or before merging |
| `receiving-code-review` | When receiving code review feedback, before implementing suggestions |
| `using-git-worktrees` | When starting feature work that needs isolation or before executing plans |
| `finishing-a-development-branch` | When implementation is complete, all tests pass, and you need to integrate |
| `verification-before-completion` | When about to claim work is complete — requires running verification commands |
| `writing-skills` | When creating or editing skills |
| `using-superpowers` | Introduction to the skills system |

## Tool Mapping

Skills were originally written with Claude Code tool names. When you encounter these in a skill, use the VS Code Copilot Chat equivalent:

| Skill references | Copilot Chat tool to use |
|-----------------|------------------------|
| `Read` (file reading) | `read_file` |
| `Write` (file creation) | `create_file` |
| `Edit` (file editing) | `replace_string_in_file` or `multi_replace_string_in_file` |
| `Bash` (run commands) | `run_in_terminal` |
| `Grep` (search file content) | `grep_search` |
| `Glob` (search files by name) | `file_search` |
| `Skill` tool (invoke a skill) | `read_file` on `skills/<name>/SKILL.md` |
| `WebFetch` | `fetch_webpage` |
| `Task` tool (dispatch subagent) | `runSubagent` (see Subagent Dispatch below) |
| Multiple `Task` calls (parallel) | Multiple `runSubagent` calls |
| `TodoWrite` (task tracking) | `manage_todo_list` |
| `WebSearch` | `fetch_webpage` with a search engine URL |
| `EnterPlanMode` / `ExitPlanMode` | No equivalent — stay in the main session |
| `ListDir` | `list_dir` |

### Subagent Dispatch

When a skill references a named agent type (e.g. `superpowers:code-reviewer`):

1. Find the agent's prompt file (e.g., `agents/code-reviewer.md` or the skill's local prompt template)
2. Read the prompt content
3. Fill any template placeholders (`{BASE_SHA}`, `{WHAT_WAS_IMPLEMENTED}`, etc.)
4. Call `runSubagent` with the filled content as the `prompt`

Agent types:
| Agent reference | Copilot Chat equivalent |
|----------------|------------------------|
| `general-purpose` | `runSubagent` (default agent) |
| `Explore` | `runSubagent` with `agentName: "Explore"` |
| Named agents (e.g. `superpowers:code-reviewer`) | `runSubagent` with the agent's prompt file content as the `prompt` |

### Additional Copilot Chat Tools

These tools are available but have no equivalent in the skill documents:

| Tool | Purpose |
|------|---------|
| `semantic_search` | Natural language search across the codebase |
| `vscode_listCodeUsages` | Find all usages of a symbol |
| `vscode_renameSymbol` | Semantics-aware rename across workspace |
| `view_image` | View image files |
| `vscode_askQuestions` | Ask the user clarifying questions with options |
| `get_errors` | Get compile/lint errors in files |
| `memory` | Persistent memory across conversations |

## Red Flags

These thoughts mean STOP — you're rationalizing:

| Thought | Reality |
|---------|---------|
| "This is just a simple question" | Questions are tasks. Check for skills. |
| "I need more context first" | Skill check comes BEFORE clarifying questions. |
| "Let me explore the codebase first" | Skills tell you HOW to explore. Check first. |
| "This doesn't need a formal skill" | If a skill exists, use it. |
| "I remember this skill" | Skills evolve. Read current version. |
| "The skill is overkill" | Simple things become complex. Use it. |
| "I'll just do this one thing first" | Check BEFORE doing anything. |

## Instruction Priority

1. **User's explicit instructions** (copilot-instructions.md, direct requests) — highest priority
2. **Skills** — override default system behavior where they conflict
3. **Default system prompt** — lowest priority
</EXTREMELY_IMPORTANT>
