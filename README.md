# Copilot Chat Skills Template

A collection of composable development skills for VS Code Copilot Chat, adapted from [Superpowers](https://github.com/supercorp-ai/superpower). Copy this into any repository to give Copilot Chat structured workflows for TDD, debugging, planning, code review, and more.

## Setup

1. Copy this template into your project root (or use it as a GitHub template repo)
2. The `.github/copilot-instructions.md` file is automatically loaded by VS Code Copilot Chat
3. Skills are loaded on demand from the `skills/` directory

That's it. No plugins, no extensions, no configuration.

## How It Works

`.github/copilot-instructions.md` tells Copilot Chat about the skills system. Before any response, Copilot checks if a skill applies and loads it via `read_file` on the appropriate `skills/<name>/SKILL.md`. The skill then guides behavior for that task.

## Available Skills

| Skill | Purpose |
|-------|---------|
| `brainstorming` | Collaborative design before implementation |
| `writing-plans` | Create detailed implementation plans |
| `executing-plans` | Execute plans step-by-step with verification |
| `subagent-driven-development` | Execute plans via subagents with two-stage review |
| `dispatching-parallel-agents` | Parallelize independent problems across subagents |
| `test-driven-development` | Red-green-refactor cycle enforcement |
| `systematic-debugging` | Root cause analysis before fixes |
| `requesting-code-review` | Dispatch code reviewer subagent |
| `receiving-code-review` | Handle review feedback with technical rigor |
| `using-git-worktrees` | Isolated workspaces for feature branches |
| `finishing-a-development-branch` | Verify, merge, and clean up |
| `verification-before-completion` | Evidence before completion claims |
| `writing-skills` | Create new skills using TDD |
| `using-superpowers` | Introduction to the skills system |

## Tool Mapping

Skills reference tool names from their original environment. Copilot Chat automatically maps them:

| In skills | Copilot Chat uses |
|-----------|-------------------|
| `Read` | `read_file` |
| `Write` | `create_file` |
| `Edit` | `replace_string_in_file` |
| `Bash` | `run_in_terminal` |
| `Grep` | `grep_search` |
| `Glob` | `file_search` |
| `Task` | `runSubagent` |
| `TodoWrite` | `manage_todo_list` |

## Customization

- **Add project-specific instructions** to `.github/copilot-instructions.md` below the skills section
- **Add new skills** by creating `skills/<skill-name>/SKILL.md` and adding an entry to the Available Skills table in `.github/copilot-instructions.md`
- **Modify skills** to fit your workflow — they're just markdown files

## Structure

```
.github/
  copilot-instructions.md    # Auto-loaded by Copilot Chat
skills/
  brainstorming/             # Each skill is a directory
    SKILL.md                 # Main skill document (required)
    *.md                     # Supporting references
  ...
agents/
  code-reviewer.md           # Agent prompts for subagent dispatch
```

## License

Adapted from [Superpowers](https://github.com/supercorp-ai/superpower) (MIT License).
