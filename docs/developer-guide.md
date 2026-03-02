# Claude Code Skills Developer Guide

A comprehensive guide to building custom skills that extend Claude Code's capabilities.

## Table of Contents

- [Overview](#overview)
- [How the Plugin System Works](#how-the-plugin-system-works)
- [Skill Architecture](#skill-architecture)
- [Skill Types](#skill-types)
- [Building Your First Skill](#building-your-first-skill)
- [Design Patterns](#design-patterns)
- [Code Walkthrough](#code-walkthrough)
- [Best Practices](#best-practices)
- [Testing and Iteration](#testing-and-iteration)
- [Reference](#reference)

## Overview

This repository provides a plugin system that extends Claude Code through custom skills. Skills are specialized markdown files with YAML frontmatter that provide:

- **Behavioral conditioning**: Make Claude proactively use certain tools
- **Workflow automation**: Step-by-step processes for complex tasks
- **Domain knowledge**: Reference material and integration patterns
- **Custom commands**: Shortcuts for common operations

Skills are invoked by users with `/skill-name` syntax and loaded automatically when Claude Code starts.

### What Makes This System Unique

Unlike traditional documentation or prompts, skills:
- Are **hot-loaded** on Claude Code restart
- Provide **behavioral conditioning** to override Claude's default caution
- Use **trigger patterns** to make Claude act proactively
- Support **skill composition** (skills can reference other skills)

### Prerequisites

- Claude Code CLI installed and configured
- Basic understanding of markdown and YAML
- Familiarity with command-line tools

## How the Plugin System Works

### Discovery and Loading

The plugin system is configured in `.claude-plugin/plugin.json`:

```json
{
  "name": "custom-skills",
  "version": "1.0.0",
  "description": "Custom skills library for Claude Code",
  "skills": [
    "./skills/"
  ]
}
```

**How it works** (.claude-plugin/plugin.json:15-17):
1. Claude Code reads `plugin.json` on startup
2. Scans directories listed in the `skills` array
3. Discovers all markdown files with valid YAML frontmatter
4. Loads skill content into Claude's context when invoked

### Invocation Flow

```
User types: /doc-gen
    ↓
Claude Code matches "doc-gen" to skill frontmatter name
    ↓
Loads plugins/custom-skills/skills/doc-gen/SKILL.md content
    ↓
Claude receives skill instructions and executes workflow
```

### File Organization

```
.claude-plugin/
  plugin.json           # Plugin configuration
plugins/
  custom-skills/        # Plugin directory
    skills/             # Skills library
      doc-gen/
        SKILL.md        # Skill definition
SKILL_TEMPLATE.md       # Boilerplate for new skills
GETTING_STARTED.md      # Comprehensive guide
QUICK_REFERENCE.md      # Quick lookup
CLAUDE.md              # Repository instructions for Claude
```

## Skill Architecture

### File Structure

Every skill is a markdown file with three components:

```markdown
---
name: skill-name
description: Brief one-line description
tags: [category, type]
---

# Skill Title

[Skill content and instructions]
```

### Frontmatter Fields

| Field | Required | Purpose | Example |
|-------|----------|---------|---------|
| `name` | Yes | Unique identifier for invocation | `doc-gen`, `github-gateway` |
| `description` | Yes | Short summary for help text | `Generate documentation from code` |
| `tags` | Optional | Categorization and search | `[workflow, documentation]` |

**Naming convention** (SKILL_TEMPLATE.md:2):
- Use lowercase with hyphens: `my-skill` not `MySkill` or `my_skill`
- Match directory name for clarity
- Use descriptive, action-oriented names

### Content Structure

Skills typically include these sections:

1. **Purpose**: What problem this solves
2. **When to Use**: Scenarios for invocation
3. **Process/Workflow**: Step-by-step instructions
4. **Examples**: Concrete usage demonstrations
5. **Critical Rules**: Non-negotiable requirements with `<CRITICAL>` tags
6. **Reference**: Tables, commands, patterns
7. **Tips**: Best practices and gotchas

## Skill Types

### 1. Workflow Skills

**Purpose**: Provide step-by-step processes for complex tasks.

**Location**: `skills/workflows/`

**Example**: Documentation Generator (`/doc-gen`)

**Structure** (plugins/custom-skills/skills/doc-gen/SKILL.md:27-122):
```markdown
## Process

### 1. Gather Requirements
Ask the user to provide:
- File paths
- Prompt
- Output file

### 2. Read and Analyze Files
For each provided file:
- Read using Read tool
- Analyze functionality
- Identify patterns

### 3. Generate Documentation
Create documentation with:
- Introduction section
- Architecture section
- Code walkthrough
- How-to section
```

**Key characteristics**:
- Numbered steps with clear actions
- Concrete commands and examples
- User explicitly invokes when needed
- Focuses on process, not proactive behavior

### 2. Integration Skills (Behavioral Conditioning)

**Purpose**: Make Claude proactively use tools without being asked.

**Location**: `skills/integrations/`

**Example**: GitHub Gateway (from system-reminder)

**Structure**:
```markdown
<CRITICAL>
You MUST use the gh CLI proactively. This is NOT optional.
When GitHub context could help - fetch it IMMEDIATELY.
</CRITICAL>

## Trigger Patterns

| Pattern | Action |
|---------|--------|
| PR mentioned (PR #123) | Fetch PR details immediately |
| Issue referenced (#456) | Get issue details, comments |

## Anti-Rationalization

These are NOT valid reasons to skip gh CLI:

| Thought | Reality |
|---------|---------|
| "I'll check that later" | NO. Check it NOW. |
```

**Key characteristics**:
- Uses imperatives: "MUST", "NEVER wait", "fetch IMMEDIATELY"
- Defines trigger patterns for automatic action
- Includes anti-rationalization tables
- Overrides Claude's default caution

### 3. Knowledge Base Skills

**Purpose**: Provide domain-specific knowledge and reference material.

**Location**: `skills/knowledge/`

**Example**: API documentation patterns, security checklists

**Structure**:
```markdown
## Reference Information

| Pattern | Implementation | Example |
|---------|----------------|---------|
| REST endpoint | Express router | `app.get('/api/users')` |
| Auth middleware | JWT validation | `verifyToken(req, res, next)` |

## Best Practices

- Validate input at API boundaries
- Use prepared statements for SQL
- Return appropriate status codes
```

**Key characteristics**:
- Heavy use of tables for quick reference
- Categorized information
- Examples with context
- Links to external resources

## Building Your First Skill

Let's create a simple test runner workflow skill.

### Step 1: Create Skill Directory

```bash
mkdir -p plugins/custom-skills/skills/test-runner
```

### Step 2: Create SKILL.md

Create `plugins/custom-skills/skills/test-runner/SKILL.md`:

```markdown
---
name: custom-skills:test-runner
description: Run tests with comprehensive reporting
tags: [workflow, testing, quality]
---

# Test Runner Workflow

Run project tests with pre-checks and comprehensive reporting.

## Purpose

Automate the test execution workflow with safety checks and clear output formatting.

## When to Use

Invoke this skill when:
- You've completed implementing a feature
- You want to verify code changes
- Before committing or creating a PR
- After fixing a bug

## Process

### 1. Pre-Test Checks

Verify environment before running tests:

```bash
# Check if test framework is available
npm test --version
```

### 2. Run Tests

Execute tests with appropriate flags:

```bash
# Run all tests
npm test

# Run with coverage
npm test -- --coverage

# Run specific test file
npm test path/to/test.spec.ts
```

### 3. Report Results

Analyze test output:
- Total tests run
- Passed vs failed
- Coverage percentage (if available)
- Failed test details

### 4. Next Actions

Based on results:
- ✅ All passing → Ready to commit
- ❌ Failures → Review failed tests, fix issues
- ⚠️ Low coverage → Consider adding tests

## Examples

### Example 1: Basic Test Run

**User Input**: "Run the tests"

**Actions**:
1. Execute `npm test`
2. Parse output
3. Report summary

**Output**:
```
✅ Tests passed: 45/45
📊 Coverage: 87%
⏱️  Duration: 12.3s
```

### Example 2: Specific Test File

**User Input**: "Run tests for the auth module"

**Actions**:
1. Find test files matching "auth"
2. Execute `npm test src/auth/*.test.ts`
3. Report results

## Critical Rules

<CRITICAL>
- ALWAYS run tests before reporting success
- NEVER claim tests pass without actually running them
- ALWAYS report failed test details
- NEVER skip pre-test checks
</CRITICAL>

## Tips

- Check for test configuration files (jest.config.js, .mocharc)
- Look at package.json scripts for test commands
- Consider running linter before tests
- Save test reports for CI/CD integration
```

### Step 3: Test the Skill

```bash
# Restart Claude Code to load the skill
exit
claude

# Invoke your new skill
/custom-skills:test-runner
```

### Step 4: Iterate

Observe Claude's behavior and refine:
- Are instructions clear enough?
- Does Claude follow all steps?
- Are examples helpful?
- Do critical rules work as expected?

## Design Patterns

### Pattern 1: Critical Boundaries

Use `<CRITICAL>` tags for non-negotiable rules (SKILL_TEMPLATE.md:61-64):

```markdown
<CRITICAL>
You MUST validate user input before database queries.
This is NOT optional.
</CRITICAL>
```

**When to use**:
- Safety requirements (no destructive actions without confirmation)
- Correctness requirements (always read files before editing)
- Security requirements (never commit secrets)

**When NOT to use**:
- Preferences or style choices
- Nice-to-have suggestions
- General best practices

### Pattern 2: Reference Tables

Make information scannable with tables (GETTING_STARTED.md:249-254):

```markdown
| Command | Purpose | Example |
|---------|---------|---------|
| `npm test` | Run all tests | `npm test` |
| `npm test -- --coverage` | Run with coverage | See coverage report |
```

**Best for**:
- Commands and flags
- Configuration options
- Error codes and solutions
- Trigger patterns

### Pattern 3: Trigger Patterns

For behavioral conditioning, define when to act (GETTING_STARTED.md:68-72):

```markdown
## Trigger Patterns

Use tool proactively when you detect:

| Pattern | Action |
|---------|--------|
| PR mentioned (PR #123) | Fetch PR details immediately |
| "test failing" | Run tests to investigate |
```

### Pattern 4: Anti-Rationalization

Counter Claude's tendency to wait or ask (GETTING_STARTED.md:261-269):

```markdown
## Anti-Rationalization

These are NOT valid reasons to skip validation:

| Thought | Reality |
|---------|---------|
| "I'll validate later" | NO. Validate NOW. |
| "The user can check" | NO. YOU check. |
```

### Pattern 5: Progressive Disclosure

Structure content from general to specific (plugins/custom-skills/skills/doc-gen/SKILL.md:55-84):

```markdown
## Documentation Structure

### Introduction Section
- What this guide covers
- Prerequisites

### Architecture Section
- High-level overview
- Component relationships

### Code Walkthrough
- Detailed implementation
- Code snippets with explanations
```

## Code Walkthrough

### Example: Doc Generator Skill

Let's walk through the documentation generator skill implementation.

#### Frontmatter (plugins/custom-skills/skills/doc-gen/SKILL.md:1-5)

```markdown
---
name: custom-skills:doc-gen
description: Generate onboarding and guide documentation from code files
tags: [documentation, workflow, onboarding]
---
```

**What this does**:
- Sets invocation command to `/custom-skills:doc-gen`
- Provides description for help text
- Tags for organization and search

#### Process Section (plugins/custom-skills/skills/doc-gen/SKILL.md:29-34)

```markdown
### 1. Gather Requirements

Ask the user to provide:
- **File paths**: Specific files to document
- **Prompt**: What kind of documentation to generate
- **Output file**: Where to save the documentation
```

**Design choice**: Explicitly asks for three pieces of information upfront. This prevents back-and-forth and ensures Claude has all context needed.

#### Read and Analyze (plugins/custom-skills/skills/doc-gen/SKILL.md:36-51)

```markdown
For each provided file:
```bash
# Read the files
Read src/file1.ts
Read src/file2.py
```

Analyze:
- Main purpose and functionality
- Key functions, classes, or components
- Dependencies and relationships
```

**Key points**:
- Uses concrete tool names: "Read tool"
- Provides example commands
- Lists specific things to analyze

#### Critical Rules (plugins/custom-skills/skills/doc-gen/SKILL.md:273-280)

```markdown
<CRITICAL>
- ALWAYS read ALL specified files before generating documentation
- NEVER make up code or functionality that isn't in the files
- ALWAYS include code snippets with file references (path:line)
- NEVER include sensitive information (API keys, passwords, tokens)
</CRITICAL>
```

**Why these rules**:
- "ALWAYS read" → Prevents hallucination
- "NEVER make up" → Enforces accuracy
- "Include references" → Aids navigation
- "No sensitive info" → Security guard

#### Examples Section (plugins/custom-skills/skills/doc-gen/SKILL.md:127-171)

Shows complete input → action → output flow with concrete files and prompts. This helps Claude understand expected behavior.

### Example: Plugin Configuration

#### Plugin Metadata (.claude-plugin/plugin.json:1-14)

```json
{
  "name": "custom-skills",
  "version": "1.0.0",
  "description": "Custom skills library for Claude Code",
  "author": {
    "name": "yszoke"
  },
  "license": "MIT",
  "keywords": [
    "skills",
    "workflow",
    "documentation",
    "custom"
  ]
}
```

**Standard plugin metadata**: name, version, description for identification and discovery.

#### Skills Configuration (.claude-plugin/plugin.json:15-17)

```json
{
  "skills": [
    "./skills/"
  ]
}
```

**Critical field**: The `skills` array tells Claude Code where to find skill files. Can specify multiple directories:

```json
{
  "skills": [
    "./skills/workflows/",
    "./skills/integrations/",
    "./skills/knowledge/"
  ]
}
```

### Skill Template Structure

The template (SKILL_TEMPLATE.md) provides a complete boilerplate:

1. **Frontmatter** (lines 1-5): Name, description, tags
2. **Title** (line 7): Markdown heading
3. **Purpose** (lines 11-12): Problem statement
4. **When to Use** (lines 14-21): Scenarios
5. **Process** (lines 23-36): Step-by-step workflow
6. **Examples** (lines 38-48): Concrete demonstrations
7. **Reference** (lines 50-57): Tables and structured data
8. **Critical Rules** (lines 59-64): Non-negotiable requirements
9. **Tips** (lines 76-79): Best practices

## Best Practices

### Writing Clear Instructions

#### DO: Be Specific
```markdown
### 1. Run Tests
Execute the test suite:
```bash
npm test
```
Parse the output and report:
- Total tests
- Pass/fail count
- Duration
```

#### DON'T: Be Vague
```markdown
### 1. Run Tests
Run the tests and see what happens.
```

### Using Critical Tags

#### DO: Safety and Correctness
```markdown
<CRITICAL>
NEVER push to production without running tests.
ALWAYS read files before editing them.
</CRITICAL>
```

#### DON'T: Preferences
```markdown
<CRITICAL>
Try to write good commit messages.
It's nice to add comments.
</CRITICAL>
```

### Providing Examples

#### DO: Complete and Concrete
```markdown
### Example: Deployment

**Input**: "Deploy to staging"

**Actions**:
1. Check branch: `git branch --show-current`
2. Run tests: `npm test`
3. Build: `npm run build`
4. Deploy: `./deploy.sh staging`

**Output**: "✅ Deployed to staging: https://staging.example.com"
```

#### DON'T: Incomplete or Abstract
```markdown
### Example

Deploy the code to the environment.
```

### Structuring Content

#### DO: Scannable with Hierarchy
```markdown
## Process

### 1. Pre-checks
- Verify environment
- Check dependencies

### 2. Execute
- Run main command
- Monitor progress

### 3. Verify
- Check results
- Report status
```

#### DON'T: Wall of Text
```markdown
## Process

First you need to verify the environment and check dependencies and then run the main command while monitoring progress and then check the results and report the status.
```

### Behavioral Conditioning

#### DO: Imperatives and Triggers
```markdown
<CRITICAL>
You MUST fetch GitHub PR details when user mentions "PR #123".
Do NOT wait to be asked. Fetch IMMEDIATELY.
</CRITICAL>

## Trigger Patterns

| Pattern | Action |
|---------|--------|
| "PR #123" | `gh pr view 123` immediately |
```

#### DON'T: Suggestions
```markdown
When the user talks about PRs, you might want to consider
using the gh CLI to get information if you think it would be helpful.
```

## Testing and Iteration

### Testing Checklist

When testing a new skill:

- [ ] **Invocation**: Does `/skill-name` load the skill?
- [ ] **Instructions**: Does Claude understand and follow steps?
- [ ] **Critical rules**: Does Claude respect `<CRITICAL>` tags?
- [ ] **Examples**: Are examples clear and helpful?
- [ ] **Edge cases**: What happens with missing info or errors?
- [ ] **Proactive behavior**: For integration skills, does Claude act automatically?

### Common Issues and Solutions

| Issue | Likely Cause | Solution |
|-------|--------------|----------|
| Skill not loading | Name mismatch or invalid YAML | Check frontmatter syntax, restart Claude |
| Claude doesn't follow steps | Instructions too vague | Add concrete commands and examples |
| Critical rules ignored | Overuse of `<CRITICAL>` | Only use for must-follow rules |
| Claude asks too many questions | Missing context in skill | Add more examples and reference tables |
| Skill too aggressive | Too many imperatives | Balance with "when" conditions |

### Iteration Workflow

```bash
# 1. Edit skill file
vim plugins/custom-skills/skills/my-skill/SKILL.md

# 2. Restart Claude Code
exit
claude

# 3. Test invocation
/custom-skills:my-skill

# 4. Observe behavior
# - Does Claude understand the task?
# - Does it follow all steps?
# - Are there any errors or confusion?

# 5. Refine and repeat
```

### Testing Strategies

1. **Start Simple**: Test with minimal input first
2. **Add Complexity**: Gradually test edge cases
3. **Different Phrasings**: Try various ways users might invoke
4. **Error Scenarios**: Test with missing files, wrong paths
5. **Compare Behaviors**: Before and after skill invocation

## Reference

### Directory Structure

```
.claude-plugin/
  plugin.json                    # Plugin configuration

plugins/
  custom-skills/                 # Plugin directory
    skills/                      # Skills library
      doc-gen/                   # Documentation generator
        SKILL.md                 # Skill definition

SKILL_TEMPLATE.md                # Boilerplate for new skills
GETTING_STARTED.md               # Comprehensive guide
QUICK_REFERENCE.md               # Quick lookup
CLAUDE.md                        # Repository instructions
README.md                        # User-facing documentation
```

### Quick Command Reference

```bash
# Create new skill directory
mkdir -p plugins/custom-skills/skills/category/skill-name

# Copy template
cp SKILL_TEMPLATE.md plugins/custom-skills/skills/category/skill-name/SKILL.md

# Edit skill
vim plugins/custom-skills/skills/category/skill-name/SKILL.md

# Restart Claude Code to load
exit
claude

# Invoke skill
/custom-skills:skill-name
```

### Skill Naming Conventions

| Type | Pattern | Example |
|------|---------|---------|
| Workflow | Verb or action | `test-runner`, `deploy`, `review` |
| Integration | Service + gateway | `github-gateway`, `aws-tools` |
| Knowledge | Domain + reference | `api-docs`, `security-guide` |

### Frontmatter Fields Reference

```yaml
---
name: custom-skills:skill-name     # Required: invocation command
description: One-line summary       # Required: help text
tags: [type, domain, feature]      # Optional: categorization
---
```

### Common Skill Sections

| Section | Purpose | Required |
|---------|---------|----------|
| Purpose | Problem statement | Recommended |
| When to Use | Invocation scenarios | Recommended |
| Process | Step-by-step workflow | Required |
| Examples | Concrete demonstrations | Recommended |
| Critical Rules | Non-negotiable requirements | As needed |
| Reference | Tables, commands | As needed |
| Tips | Best practices | Optional |

### File Reference Syntax

When documenting code, use this pattern:

```markdown
The login handler is defined in src/auth/login.ts:45
```

**Format**: `path/to/file.ext:line_number`

This allows users to quickly navigate to the referenced code.

### Resources

- **Official Documentation**: [Claude Code](https://github.com/anthropics/claude-code)
- **Template Files**:
  - [SKILL_TEMPLATE.md](../SKILL_TEMPLATE.md) - Starting template
  - [GETTING_STARTED.md](../GETTING_STARTED.md) - Comprehensive guide
  - [QUICK_REFERENCE.md](../QUICK_REFERENCE.md) - Quick lookup
- **Example Skills**:
  - [doc-gen](../plugins/custom-skills/skills/doc-gen/SKILL.md) - Documentation generator

## Next Steps

### Building Your Skill Library

1. **Identify Common Tasks**: What do you do repeatedly?
2. **Start with Workflows**: Easier than behavioral conditioning
3. **Create One Skill**: Use the template and test it
4. **Iterate Based on Use**: Refine as you use it
5. **Build a Library**: Create skills for your workflow

### Skill Ideas

**Workflow Skills**:
- Code review checklist
- Deployment workflow
- Test runner with reporting
- Database migration helper
- API endpoint generator

**Integration Skills**:
- GitHub proactive usage
- AWS CLI automation
- Docker container management
- Database query helper

**Knowledge Skills**:
- API documentation patterns
- Security checklist
- Code style guide
- Architecture decision records

### Getting Help

- **Review existing skills** in the `skills/` directory
- **Check GETTING_STARTED.md** for detailed examples
- **Test frequently** to see how Claude interprets your instructions
- **Use `<CRITICAL>` tags** sparingly for must-follow rules
- **Start simple** and add complexity as needed

## Troubleshooting

### Skill Not Loading

**Symptom**: `/skill-name` doesn't work

**Possible causes**:
- Invalid YAML frontmatter
- Name mismatch between frontmatter and directory
- Skill not in configured directory
- Claude Code not restarted

**Solutions**:
```bash
# Verify frontmatter syntax (YAML validators)
# Check plugin.json skills paths
# Ensure SKILL.md exists in correct location
# Restart Claude Code
exit
claude
```

### Claude Doesn't Follow Instructions

**Symptom**: Claude skips steps or asks for clarification

**Possible causes**:
- Instructions too vague
- Missing examples
- Insufficient context
- Conflicting requirements

**Solutions**:
- Add concrete commands and examples
- Include reference tables
- Provide more context in process steps
- Test with simple scenarios first

### Critical Rules Ignored

**Symptom**: Claude doesn't respect `<CRITICAL>` tags

**Possible causes**:
- Overuse of critical tags (dilution)
- Rules conflict with each other
- Rules too vague or broad

**Solutions**:
- Only use `<CRITICAL>` for must-follow safety/correctness rules
- Be specific with requirements
- Limit to 3-5 critical rules per skill

### Skill Too Aggressive

**Symptom**: Claude acts without sufficient context or confirmation

**Possible causes**:
- Too many imperatives
- Missing conditional triggers
- Behavioral conditioning without boundaries

**Solutions**:
- Add "when" conditions to trigger patterns
- Include confirmation steps for destructive actions
- Balance proactive behavior with safety checks

---

**Last Updated**: March 2026

**Version**: 1.0.0

**License**: MIT