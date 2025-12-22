---
title: "OpenCode Skills: The AI-Augmented Developer Toolkit"
date: "2025-01-20"
description: "A modular skill system for OpenCode that extends AI capabilities through domain-specific tools. Built with Python and designed for cognitive leverage."
repoUrl: "https://github.com/kedbin/opencode-skills"
demoUrl: "https://relearn.ing/projects/opencode-skills/"
techStack: ["Python", "OpenCode", "Trello API", "CLI"]
---

## The Objective

Build a **reusable skill framework** that transforms OpenCode from a general-purpose AI assistant into a domain-specific power tool. The goal: eliminate the cognitive overhead of context-switching between tools by teaching the AI to operate them directly.

This is the practical implementation of the "augmented intelligence" philosophy—not replacing human decision-making, but **removing friction** from execution.

## The Philosophy: Cognitive Leverage Through Abstraction

Traditional workflow:
1. Think about what to do
2. Remember the API/CLI syntax
3. Look up documentation
4. Execute the command
5. Parse the output
6. Decide next action

With skills:
1. Think about what to do
2. Tell the AI
3. Done

The skill system creates an **abstraction layer** between intention and execution. Each skill is a compressed bundle of domain knowledge that the AI can deploy on demand.

> "The best interface is no interface. The best command is natural language."

## Implementation: The Skill Architecture

### Skill Definition (SKILL.md)

Every skill is defined by a markdown file with structured frontmatter:

```markdown
---
name: trello-manager
description: Manage Trello boards, lists, and cards. Use this skill when the user wants to view, create, or update their Trello tasks.
---
```

The description field is critical—it's the **trigger condition** that tells OpenCode when to activate the skill.

### Command Interface

Skills expose operations through a CLI pattern:

```bash
python3 scripts/trello_api.py <command> [args]
```

This design choice enables:
- **Composability**: Commands can be chained
- **Debuggability**: Manual testing is trivial
- **Portability**: No OpenCode-specific dependencies

### Output Optimization

All skill output is designed for **minimal context consumption**:

```
Board Name [abc123]
Another Board [def456]
```

IDs in brackets allow the AI to extract and reuse them without parsing complex JSON. This is a deliberate design for **AI-friendly output**.

## Current Skills

### Trello Manager

Full CRUD operations for Trello:
- Boards: List, create
- Lists: List, create, rename
- Cards: Create, move, delete, update
- Labels: Create, add, remove
- Checklists: Create, add items, mark complete

**Use case**: Project management, meal planning, habit tracking—anything that benefits from a kanban-style organization.

## Engineering Decisions

### Why Python?

1. **Universal availability** - Installed on virtually every development machine
2. **Minimal dependencies** - Only `requests` library required
3. **Readable by AI** - Python's clarity makes it easier for AI to understand and modify

### Why CLI over SDK?

The SDK approach would require:
- OpenCode-specific integration
- Version coupling
- Complex deployment

The CLI approach provides:
- **Zero coupling** - Works with any AI that can execute shell commands
- **Version independence** - Update skills without updating OpenCode
- **Human debugging** - Test commands manually

### Why .env Files?

Environment-based configuration follows the [12-factor app](https://12factor.net/config) methodology:
- Credentials never touch source control
- Easy rotation without code changes
- Per-environment configuration

## Future Roadmap

- **GitHub Manager** - Issues, PRs, and repository operations
- **Notion Integration** - Second brain synchronization
- **Calendar Skill** - Time blocking and scheduling
- **Prompt Library** - Meta-skill for prompt engineering patterns

## The Meta-Lesson

Building this skill system surfaced a key insight: **the best AI tools are invisible**. When OpenCode seamlessly moves a Trello card or creates a checklist, there's no friction—just thought to action.

This is the cognitive architecture goal: **reduce the distance between intention and execution to zero**.
