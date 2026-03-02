# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a Claude Code Skills plugin library that extends Claude Code capabilities through custom skills. Skills are specialized markdown files with YAML frontmatter that provide behavioral conditioning, workflows, knowledge bases, and integration patterns.

## Architecture

### Skill System

Skills are invoked with `/skill-name` syntax and loaded through the plugin system configured in `.claude-plugin/plugin.json`. Each skill is a markdown file with three components:

1. **YAML Frontmatter**: Contains `name` (used for invocation), `description`, and `tags`
2. **Content**: Instructions and behavioral conditioning that Claude receives when skill is invoked
3. **Structure**: Typically includes Purpose, When to Use, Process/Workflow, Examples, Critical Rules sections

### Skill Categories

The repository organizes skills by type:

- **`skills/workflows/`**: Step-by-step process skills (e.g., `/doc-gen` for generating documentation)
- **`skills/integrations/`**: Proactive tool usage patterns (e.g., behavioral conditioning for GitHub CLI)
- **`skills/knowledge/`**: Reference material and domain knowledge

### Key Design Patterns

1. **Behavioral Conditioning**: Skills use `<CRITICAL>` tags and anti-rationalization tables to enforce proactive behavior
2. **Trigger Patterns**: Integration skills define when to automatically use tools without waiting to be asked
3. **Workflow Decomposition**: Complex tasks are broken into numbered steps with concrete commands
4. **Reference Tables**: Information is structured in scannable tables rather than prose

## Development Workflow

### Testing New Skills

Skills are hot-loaded on Claude Code restart:

```bash
# After editing a skill file
exit          # Exit current Claude Code session
claude        # Start new session to load changes
/skill-name   # Test the skill
```

### Creating a New Skill

```bash
# 1. Create skill directory
mkdir -p skills/workflows/skill-name  # or integrations/ or knowledge/

# 2. Create SKILL.md with frontmatter
cat > skills/workflows/skill-name/SKILL.md << 'EOF'
---
name: skill-name
description: Brief one-line description
tags: [category, type]
---

# Skill Title

## Purpose
[What problem this solves]

## When to Use
[Scenarios for invocation]

## Process
[Step-by-step instructions]

## Critical Rules
<CRITICAL>
[Must-follow rules]
</CRITICAL>
EOF

# 3. Restart Claude Code
exit
claude
```

### Skill Structure Requirements

From analyzing existing skills and templates:

- **Frontmatter**: `name` must match directory name convention (lowercase, hyphens)
- **Tags**: Categorize with type (workflow/integration/knowledge) and domain
- **Critical Sections**: Use `<CRITICAL>` tags sparingly - only for must-follow safety/correctness rules
- **Examples**: Include concrete commands and outputs, not hypothetical scenarios
- **Proactive Triggers**: For integration skills, define pattern-matching tables for automatic tool use

## File Organization

```
.claude-plugin/
  plugin.json           # Plugin configuration, points to skills/ directory
skills/
  README.md            # Skills catalog
  workflows/           # Process-based skills
    doc-generator/
      SKILL.md
  integrations/        # Proactive tool usage patterns (future)
  knowledge/           # Reference material (future)
README.md              # User-facing documentation
GETTING_STARTED.md     # Comprehensive skill-building guide
SKILL_TEMPLATE.md      # Boilerplate for new skills
QUICK_REFERENCE.md     # Quick lookup for common patterns
```

## Important Concepts

### Behavioral Conditioning vs Workflow Skills

**Behavioral Conditioning** (integrations): Makes Claude proactively use tools without being asked. Uses imperatives like "MUST", "NEVER wait", "fetch IMMEDIATELY". Includes anti-rationalization sections that counter common excuses for not using tools.

**Workflow Skills** (workflows): Provides step-by-step processes for complex tasks. Uses numbered steps, command examples, and templates. User explicitly invokes when needed.

### The Plugin System

The `.claude-plugin/plugin.json` configures what Claude Code loads:

```json
{
  "skills": ["./skills/"]
}
```

Skills are discovered by scanning for markdown files with valid frontmatter in the configured directories. The `name` field in frontmatter determines the invocation command.

### Critical Rules Pattern

Skills use `<CRITICAL>` tags to create hard boundaries:

```markdown
<CRITICAL>
ALWAYS read ALL specified files before generating documentation
NEVER make up code or functionality that isn't in the files
</CRITICAL>
```

These override Claude's default caution and uncertainty. Use only for safety/correctness requirements, not preferences.

### Anti-Rationalization Tables

Integration skills include tables that counter Claude's tendency to wait or ask before acting:

| Thought | Reality |
|---------|---------|
| "I'll check that later" | NO. Check it NOW. |
| "The user can look that up" | NO. YOU look it up. |

This pattern conditions proactive tool usage.

## Current Skills

### `/doc-gen` - Documentation Generator

Located in `skills/workflows/doc-generator/SKILL.md`. Generates onboarding guides from code files.

**Workflow**: Asks for file paths, prompt, and output location → Reads files → Analyzes code → Generates markdown documentation with sections for Overview, Architecture, Code Walkthrough, How-To, Reference.

**Key behaviors**:
- Always reads files before documenting (enforced via CRITICAL tag)
- Never fabricates functionality
- Includes file:line references in documentation
- Uses progressive disclosure (overview → details)

## Resources Referenced

The documentation references:
- [Claude Code Documentation](https://github.com/anthropics/claude-code) - Official docs
- [obra/superpowers](https://github.com/obra/superpowers) - Behavioral conditioning pattern inspiration (MIT license)

## Notes for Future Development

When adding new skills:
1. Follow SKILL_TEMPLATE.md structure
2. Test thoroughly - skills directly modify Claude's behavior
3. Use tables for scannable reference information
4. Include concrete examples with real commands
5. For proactive skills, define clear trigger patterns
6. Avoid generic advice - be specific to this codebase's patterns