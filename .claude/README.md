# Claude Code Commands & Agents

This directory contains custom slash commands and agents for Claude Code, implementing the **Research → Plan → Implement** workflow from the [Advanced Context Engineering for Coding Agents](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents) talk.

## Simplified for the Talk

This is a pruned version containing only the 3 core commands and their agent dependencies:

**Commands:**
- `/research_codebase` - Research phase: explore codebase, document findings to `thoughts/research/`
- `/create_plan` - Plan phase: create implementation plans in `thoughts/plans/`
- `/implement_plan` - Implementation phase: execute plans with verification

**Agents (used by commands):**
- `codebase-locator` - Find files and components
- `codebase-analyzer` - Understand code implementation
- `codebase-pattern-finder` - Find similar patterns to model after
- `thoughts-locator` - Find existing research/plans/tickets
- `thoughts-analyzer` - Extract insights from thought documents
- `web-search-researcher` - Web research when needed

**Simplified `thoughts/` structure:**
```
thoughts/
├── research/    # Research documents (output of /research_codebase)
├── plans/       # Implementation plans (output of /create_plan)
└── tickets/     # Ticket documentation (input to /create_plan)
```

Removed: user-specific directories, cross-repo thoughts, searchable hardlinks, and 24 other commands not part of the core workflow.

## Usage

1. `/research_codebase` - Start here to understand the codebase
2. `/create_plan` - Create a detailed implementation plan
3. `/implement_plan thoughts/plans/your-plan.md` - Execute the plan
