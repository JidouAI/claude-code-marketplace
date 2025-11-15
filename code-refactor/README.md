# Code Refactor Plugin

A Claude Code plugin that provides systematic, intelligent code refactoring through a three-phase workflow using specialized AI agents.

## Overview

The Code Refactor plugin helps developers refactor codebases with a focus on simplicity, readability, and maintainability. It leverages three specialized agents to understand, design, and validate refactoring changes.

## Features

- **Systematic Refactoring Workflow**: Three-phase approach ensuring thorough analysis before changes
- **Specialized AI Agents**: Code Explorer, Code Architect, and Code Reviewer working together
- **Best Practices Enforcement**: Emphasizes simplicity, readability, debugging ease, and maintainability
- **Anti-Over-Engineering**: Actively prevents unnecessary complexity and over-design

## Installation

```bash
# Install the plugin
claude-code plugin install code-refactor
```

## Usage

Use the `/refactor` slash command to start a refactoring session:

```bash
/refactor
```

Then specify what you want to refactor when prompted, for example:

```text
Refactor the authentication system to use a more modular approach
```

## Three-Phase Workflow

### Phase 1: Deep Codebase Understanding

The **code-explorer** agent analyzes your current implementation:

- Traces execution paths and data flows
- Maps architecture layers and dependencies
- Identifies existing patterns and design decisions
- Documents current strengths and weaknesses

### Phase 2: Refactoring Architecture Design

The **code-architect** agent designs the improved architecture:

- Creates implementation blueprints based on discovered patterns
- Makes confident architectural decisions
- Specifies files to modify and component responsibilities
- Ensures simplicity and avoids over-engineering
- Optimizes for readability and maintainability

### Phase 3: Implementation & Quality Assurance

Implementation followed by the **code-reviewer** agent validation:

- Reviews for bugs, logic errors, and security issues
- Verifies adherence to project conventions
- Ensures code quality improvements
- Validates functionality preservation

## Core Principles

1. **Understand Before Acting** - Deeply analyze before making changes
2. **Plan Systematically** - Create comprehensive plans before implementation
3. **Maintain Quality** - Improve code while preserving functionality
4. **Follow Conventions** - Respect existing project patterns
5. **Keep It Simple** - Avoid over-engineering and unnecessary complexity
6. **Prioritize Readability** - Code should be easy to read and understand
7. **Enable Debugging** - Structure code for easy troubleshooting
8. **Ease Maintenance** - Design for future developers

## Code Quality Standards

### Simplicity First

- Avoid unnecessary abstractions and architectural complexity
- Prefer composition over inheritance
- Use straightforward control flow over clever tricks
- Question whether each abstraction adds real value

### Readability Over Cleverness

- Use descriptive variable and function names
- Keep functions short and focused
- Add comments only to explain "why", not "what"
- Prefer explicit code over implicit magic

### Debugging-Friendly Code

- Design components with clear boundaries
- Use meaningful error messages
- Avoid deep nesting and complex call chains
- Make it easy to add logging or breakpoints

### Maintenance-First Design

- Write code that's easy to modify
- Keep related code together (high cohesion)
- Minimize dependencies (low coupling)
- Document non-obvious decisions

## Anti-Patterns to Avoid

The plugin actively prevents:

- Over-engineering simple problems
- Premature optimization
- "Just in case" abstractions
- Using advanced patterns for simple problems
- Sacrificing readability for minor gains
- Deep inheritance hierarchies

## Agents

### code-explorer

**Purpose**: Deeply analyze existing codebase features

**Capabilities**:

- Trace execution paths from entry to output
- Map architecture layers
- Understand patterns and abstractions
- Document dependencies

### code-architect

**Purpose**: Design feature architectures

**Capabilities**:

- Analyze existing codebase patterns
- Make confident architectural decisions
- Provide implementation blueprints
- Design component responsibilities and data flows

### code-reviewer

**Purpose**: Review code quality

**Capabilities**:

- Detect bugs and security vulnerabilities
- Verify project convention adherence
- Identify code quality issues
- Use confidence-based filtering for high-priority issues

## Example

```text
User: "Refactor the authentication system to use a more modular approach"

Assistant response flow:
1. Clarifies requirements (what needs refactoring, specific issues, constraints)
2. Launches code-explorer to analyze current authentication implementation
3. Launches code-architect to design the modular architecture
4. Implements the refactoring based on the blueprint
5. Launches code-reviewer to validate the changes
6. Presents results with summary, improvements, and file references
```

## Project Structure

```text
code-refactor/
├── .claude-plugin/
│   └── plugin.json       # Plugin metadata
├── agents/
│   ├── code-explorer.md  # Deep codebase analysis agent
│   ├── code-architect.md # Architecture design agent
│   └── code-reviewer.md  # Code quality review agent
├── commands/
│   └── refactor.md       # Main refactor command
└── README.md             # This file
```

## Contributing

Contributions are welcome! Please ensure any changes:

- Follow the simplicity-first principle
- Maintain code quality standards
- Include appropriate documentation
- Preserve the three-phase workflow

## Author

Steven Shen

## License

MIT

## Version

1.0.0
