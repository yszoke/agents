---
name: custom-skills:doc-gen
description: Generate onboarding and guide documentation from code files
tags: [documentation, workflow, onboarding]
---

# Documentation Generator

Generate comprehensive onboarding guides and documentation from specified code files.

## Purpose

Transform code files into readable onboarding documentation, tutorials, or guides based on user requirements. Useful for:
- Creating team onboarding materials
- Generating "how it works" guides
- Documenting complex features
- Explaining code architecture to newcomers

## When to Use

Invoke this skill when you need to:
- Create onboarding documentation for new team members
- Document a feature or component
- Generate a guide explaining how code works
- Create tutorials from existing code

## Process

### 1. Gather Requirements

Ask the user to provide:
- **File paths**: Specific files to document (e.g., `src/auth/login.ts`, `api/users.py`)
- **Prompt**: What kind of documentation to generate (e.g., "Explain how authentication works", "Create a guide for the payment flow")
- **Output file**: Where to save the documentation (default: `docs/generated-guide.md`)

### 2. Read and Analyze Files

For each provided file:
```bash
# Read the files
Read src/file1.ts
Read src/file2.py
Read config/settings.js
```

Analyze:
- Main purpose and functionality
- Key functions, classes, or components
- Dependencies and relationships
- Configuration or environment requirements
- Important patterns or design decisions

### 3. Generate Documentation

Create documentation that includes:

#### Introduction Section
- What this guide covers
- Prerequisites (tools, knowledge, access)
- Overview of the feature/component

#### Architecture/Flow Section
- High-level architecture diagram (ASCII or description)
- Data flow or request flow
- Component relationships
- Key design decisions

#### Code Walkthrough Section
- Explain each file's purpose
- Highlight important functions/classes
- Show code snippets with explanations
- Note configuration or environment variables

#### How-To Section
- Step-by-step instructions for common tasks
- Setup instructions
- Testing/debugging tips
- Common pitfalls and solutions

#### Reference Section
- API endpoints (if applicable)
- Key functions/classes reference
- Configuration options
- Links to related docs or resources

### 4. Format and Save

Write documentation in clean markdown format:
```markdown
# [Feature Name] Guide

## Overview
Brief introduction...

## Architecture
How it works...

## Getting Started
Setup steps...

## Code Walkthrough
Detailed explanations...

## Common Tasks
How to do X, Y, Z...

## Reference
Quick lookup information...

## Troubleshooting
Common issues...
```

Save to specified output file (or default location).

### 5. Provide Summary

After generating documentation:
- Confirm file location
- Provide a brief summary of what was documented
- Suggest any additional files that might be relevant
- Offer to refine or expand specific sections

## Example Usage

### Example 1: Authentication System Guide

**User Input:**
```
Files:
- src/auth/login.ts
- src/auth/middleware.ts
- src/auth/tokens.ts

Prompt: "Create an onboarding guide explaining how our authentication system works, including login flow and JWT token handling."

Output: docs/auth-guide.md
```

**Generated Documentation:**
```markdown
# Authentication System Guide

## Overview
This guide explains how authentication works in our application, covering the login flow, JWT token generation, and authentication middleware.

## Architecture
[Authentication flow diagram]
1. User submits credentials
2. Login handler validates
3. JWT token generated
4. Token stored in httpOnly cookie
5. Middleware validates on subsequent requests

## Code Walkthrough

### Login Handler (src/auth/login.ts)
The `loginHandler` function...
[Explanation with code snippets]

### JWT Token Service (src/auth/tokens.ts)
Token generation and verification...
[Explanation with code snippets]

### Auth Middleware (src/auth/middleware.ts)
Request authentication...
[Explanation with code snippets]

## Getting Started
...
```

### Example 2: Payment Integration Guide

**User Input:**
```
Files:
- api/payments/stripe.py
- api/payments/webhooks.py
- models/payment.py

Prompt: "Document the Stripe payment integration for new developers, including webhook handling."

Output: docs/payments-guide.md
```

## Documentation Templates

### For API Features
```markdown
# [Feature] Guide

## Overview
What this feature does

## API Endpoints
- POST /api/endpoint - Purpose
- GET /api/endpoint/:id - Purpose

## Implementation
Code walkthrough

## Testing
How to test locally

## Deployment Considerations
Production notes
```

### For Component/Service
```markdown
# [Component] Guide

## Purpose
What problem it solves

## Architecture
How it's structured

## Key Classes/Functions
Reference with examples

## Usage
How to use it

## Configuration
Environment variables, settings
```

### For Data Flow
```markdown
# [Flow] Guide

## Overview
What happens when...

## Step-by-Step Flow
1. User action
2. System processes
3. Data transformations
4. Final result

## Code Implementation
Where each step happens

## Error Handling
What can go wrong
```

## Best Practices

### Writing Style
- **Clear and conversational**: Write for developers new to the codebase
- **Progressive disclosure**: Start with overview, then details
- **Code snippets**: Include relevant snippets, not full files
- **Visual aids**: Use ASCII diagrams, flowcharts, or descriptions
- **Actionable**: Include setup steps, commands, examples

### Structure
- **Logical flow**: General → Specific
- **Scannable**: Use headers, lists, tables
- **Self-contained**: Include prerequisites and context
- **Navigable**: Link to related docs and resources

### Content
- **Explain WHY**: Not just what the code does, but why it's designed that way
- **Common tasks**: Include practical how-to sections
- **Pitfalls**: Warn about common mistakes
- **Examples**: Real usage examples help understanding

## Critical Rules

<CRITICAL>
- ALWAYS read ALL specified files before generating documentation
- NEVER make up code or functionality that isn't in the files
- ALWAYS include code snippets with file references (path:line)
- NEVER include sensitive information (API keys, passwords, tokens)
- ALWAYS verify file paths before reading
- NEVER skip the user's prompt requirements
</CRITICAL>

## Proactive Behavior

When user mentions:
- "document this" → Ask for files and prompt, then generate
- "create a guide for" → Identify relevant files or ask user
- "explain how [feature] works" → Offer to generate documentation
- "onboarding docs" → Use this skill

## File Selection Tips

### Help Users Choose Files

If user isn't sure which files to include:
1. Search for relevant files: `Glob **/*auth*.ts`
2. Suggest starting with entry points (main files, routers)
3. Include configuration files if relevant
4. Add tests for usage examples
5. Recommend 3-7 files for focused documentation

### Typical File Patterns

| Feature Type | Typical Files |
|-------------|---------------|
| API Endpoint | Router, handler, model, middleware |
| Frontend Component | Component, hooks, API client, types |
| Service/Module | Service class, helpers, config, tests |
| Data Flow | Entry point, processors, storage, output |

## Tips

- **Start broad, then narrow**: Begin with overview before diving into code
- **Use real examples**: Pull examples from tests or actual usage
- **Keep it updated**: Suggest where in the codebase this doc should live
- **Link liberally**: Reference other docs, external resources
- **Test your docs**: Ensure instructions actually work

## Output Format

Always save as markdown with:
- Clear headers (# ## ###)
- Code blocks with language tags (\`\`\`typescript)
- File references (src/auth/login.ts:45)
- Links to related resources
- Table of contents for longer docs

## Follow-Up Actions

After generating documentation:
- Offer to expand specific sections
- Suggest additional files to document
- Recommend where to add cross-references
- Ask if any areas need clarification