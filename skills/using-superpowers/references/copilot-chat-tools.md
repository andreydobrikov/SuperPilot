# VS Code Copilot Chat Tool Mapping

Skills use Claude Code tool names. When you encounter these in a skill, use your platform equivalent:

| Skill references | VS Code Copilot Chat equivalent |
|-----------------|-------------------------------|
| `Read` (file reading) | `read_file` |
| `Write` (file creation) | `create_file` |
| `Edit` (file editing) | `replace_string_in_file` or `multi_replace_string_in_file` |
| `Bash` (run commands) | `run_in_terminal` |
| `Grep` (search file content) | `grep_search` |
| `Glob` (search files by name) | `file_search` |
| `Skill` tool (invoke a skill) | `read_file` on `skills/<name>/SKILL.md` |
| `WebFetch` | `fetch_webpage` |
| `Task` tool (dispatch subagent) | `runSubagent` (see [Subagent dispatch](#subagent-dispatch)) |
| Multiple `Task` calls (parallel) | Multiple `runSubagent` calls |
| `TodoWrite` (task tracking) | `manage_todo_list` |
| `WebSearch` | `fetch_webpage` with a search engine URL |
| `EnterPlanMode` / `ExitPlanMode` | No equivalent — stay in the main session |
| `ListDir` | `list_dir` |

## Subagent dispatch

VS Code Copilot Chat's `runSubagent` tool dispatches a stateless agent that returns a single result:

| Claude Code agent | Copilot Chat equivalent |
|-------------------|------------------------|
| `general-purpose` | `runSubagent` (default agent) |
| `Explore` | `runSubagent` with `agentName: "Explore"` |
| Named plugin agents (e.g. `superpowers:code-reviewer`) | `runSubagent` with the agent prompt inlined |

When a skill references a named agent type:

1. Find the agent's prompt file (e.g., `agents/code-reviewer.md` or the skill's local prompt template)
2. Read the prompt content
3. Fill any template placeholders (`{BASE_SHA}`, `{WHAT_WAS_IMPLEMENTED}`, etc.)
4. Call `runSubagent` with the filled content as the `prompt`

## Additional VS Code Copilot Chat tools

These tools are available in Copilot Chat but have no Claude Code equivalent:

| Tool | Purpose |
|------|---------|
| `semantic_search` | Natural language search across the codebase |
| `vscode_listCodeUsages` | Find all usages of a symbol |
| `vscode_renameSymbol` | Semantics-aware rename across workspace |
| `view_image` | View image files |
| `vscode_askQuestions` | Ask the user clarifying questions with options |
| `get_errors` | Get compile/lint errors in files |
| `memory` | Persistent memory across conversations |
