# Skills Library

This directory contains custom skills for Claude Code.

## Available Skills

### Workflows

**[doc-generator](workflows/doc-generator/)** (`/doc-gen`)
- Generate onboarding and guide documentation from code files
- Takes file paths and a prompt, produces comprehensive markdown documentation
- Perfect for creating team onboarding materials and explaining how code works

## Using Skills

Invoke skills in Claude Code with the `/skill-name` command:

```bash
/doc-gen    # Generate documentation from code files
```

## Creating New Skills

### Quick Start

1. Create a new directory in the appropriate category:
   ```bash
   mkdir -p skills/workflows/my-skill
   ```

2. Create a `SKILL.md` file with frontmatter:
   ```markdown
   ---
   name: my-skill
   description: Brief description
   tags: [category, type]
   ---

   # My Skill

   Your skill content here...
   ```

3. Restart Claude Code to load the new skill

### Skill Structure

```
skills/
└── workflows/           # Process-based skills
    └── skill-name/
        └── SKILL.md     # Skill definition
```

### Tips

- **Be specific**: Clear, actionable instructions work best
- **Use tables**: Make information scannable
- **Add examples**: Show actual commands and expected behavior
- **Use `<CRITICAL>` tags**: For must-follow rules
- **Test thoroughly**: Invoke your skill and refine based on behavior

## Resources

- [GETTING_STARTED.md](../GETTING_STARTED.md) - Comprehensive guide to building skills
- [SKILL_TEMPLATE.md](../SKILL_TEMPLATE.md) - Starting template
- [Claude Code Documentation](https://github.com/anthropics/claude-code)