# Claude Code Skills Library

A library of custom skills for extending Claude Code capabilities.

## Available Skills

### `/doc-gen` - Documentation Generator

Generate comprehensive onboarding guides and documentation from code files.

**Use case**: Transform code files into readable documentation, tutorials, or guides based on your requirements.

**How to use**:
```bash
/doc-gen
```

Then provide:
- **Files**: Paths to code files to document
- **Prompt**: What kind of documentation to generate
- **Output**: Where to save the documentation (default: `docs/generated-guide.md`)

**Example**:
```
Files: src/auth/login.ts, src/auth/middleware.ts
Prompt: Create an onboarding guide explaining how authentication works
Output: docs/auth-guide.md
```

[Full documentation →](skills/workflows/doc-generator/)

## Getting Started

### Installation

The plugin is already configured in your Claude Code settings. Simply restart Claude Code:

```bash
exit
claude
```

### Creating New Skills

1. Check out [GETTING_STARTED.md](GETTING_STARTED.md) for detailed guidance
2. Use [SKILL_TEMPLATE.md](SKILL_TEMPLATE.md) as a starting point
3. See [QUICK_REFERENCE.md](QUICK_REFERENCE.md) for quick tips

### Project Structure

```
agents/
├── README.md              # This file
├── GETTING_STARTED.md     # Comprehensive guide to building skills
├── SKILL_TEMPLATE.md      # Template for new skills
├── QUICK_REFERENCE.md     # Quick reference
├── .claude-plugin/        # Plugin metadata
│   └── plugin.json
└── skills/                # Skills library
    └── workflows/
        └── doc-generator/ # Documentation generator skill
            └── SKILL.md
```

## Building Custom Skills

Skills are specialized markdown files that extend Claude Code's capabilities. Common types:

- **Workflow Skills**: Step-by-step processes (testing, deployment, review)
- **Integration Skills**: Proactive tool usage (Docker, AWS, Slack)
- **Knowledge Skills**: Reference material (API docs, standards, guides)

See [GETTING_STARTED.md](GETTING_STARTED.md) for details and examples.

## Resources

- [Claude Code Documentation](https://github.com/anthropics/claude-code)
- [Skill Building Guide](GETTING_STARTED.md)
- [Skill Template](SKILL_TEMPLATE.md)

## License

MIT