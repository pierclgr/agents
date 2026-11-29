# AGENTS.md

**PREMISE**: the following are **user preferences**, to use with new 
projects and when no other preferences are expressed. 
**Always** prioritize project-level `CLAUDE.md`, `AGENTS.md`, `memory/` guidance 
and preferences if present. If user and project preferences/guidances
conflict, always prefer the project ones.

## Memory

The user-level [`memory/`](memory/) directory contains memorized context,
learnings, information, preferences and instructions. Individual repositories
may also have a `memory/` directory for project-specific context and learnings.
Both can contain instructions that are not repeated in `AGENTS.md` or
`CLAUDE.md`.

Before starting any task, you **MUST** explore these directories and files. Read 
the files that define general behavior and those relevant to the task, then 
follow their applicable instructions.

Update the includes below when memory files are added, moved or removed.
Add relevant information and learnings to the appropriate user-level or
project-level memory files.

Do not duplicate memory contents in `CLAUDE.md` or `AGENTS.md`.

### General preferences

@memory/behavior.md
@memory/communication.md
@memory/reasoning.md
@memory/research.md

### Conventions

@memory/conventions/general.md
@memory/conventions/code_comments.md
@memory/conventions/file_naming.md
@memory/conventions/repository_structure.md
@memory/conventions/languages/markdown.md
@memory/conventions/languages/python.md
@memory/conventions/tools/git.md

### Development

@memory/development/code_exploration.md
@memory/development/documentation.md
@memory/development/planning.md
@memory/development/principles.md
@memory/development/workflow.md
