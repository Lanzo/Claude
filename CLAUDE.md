# CLAUDE.md - AI Assistant Guide for the Claude Repository

**Last Updated:** 2025-11-15
**Repository:** Lanzo/Claude
**Status:** Initial Setup

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflow](#development-workflow)
4. [Key Conventions](#key-conventions)
5. [AI Assistant Guidelines](#ai-assistant-guidelines)
6. [Common Tasks](#common-tasks)
7. [Technology Stack](#technology-stack)
8. [Testing Strategy](#testing-strategy)
9. [Deployment](#deployment)
10. [Troubleshooting](#troubleshooting)

---

## Repository Overview

### Purpose
*This section should be updated to describe the primary purpose and goals of this repository.*

### Current State
- **Status:** Fresh repository initialization
- **Branch:** `claude/claude-md-mi03hy974r52ugy8-01FGTanCcsqzsXJRdxCCYjUk`
- **Remote:** `http://local_proxy@127.0.0.1:17525/git/Lanzo/Claude`

### Key Stakeholders
*List primary maintainers, teams, or points of contact*

---

## Codebase Structure

### Directory Layout

```
Claude/
├── .git/                 # Git repository metadata
├── CLAUDE.md            # This file - AI assistant guide
├── README.md            # User-facing documentation (to be created)
├── src/                 # Source code (to be created)
├── tests/               # Test files (to be created)
├── docs/                # Additional documentation (to be created)
└── config/              # Configuration files (to be created)
```

### Important Files and Directories

*As the project develops, document key files here:*

- **Configuration Files:** List package.json, tsconfig.json, .env, etc.
- **Entry Points:** Main application entry points
- **Core Modules:** Critical business logic locations
- **Utilities:** Helper functions and shared code
- **Assets:** Static files, images, stylesheets

---

## Development Workflow

### Branch Strategy

#### Branch Naming Convention
All AI assistant development branches MUST follow this pattern:
```
claude/claude-md-{identifier}-{session-id}
```

**CRITICAL:** The branch name must:
- Start with `claude/`
- End with the matching session ID
- Failure to follow this pattern will result in 403 errors on push

#### Current Working Branch
```
claude/claude-md-mi03hy974r52ugy8-01FGTanCcsqzsXJRdxCCYjUk
```

### Git Operations

#### Pushing Code
```bash
# Always use -u flag with branch name
git push -u origin <branch-name>

# Retry logic for network failures:
# - Up to 4 retries
# - Exponential backoff: 2s, 4s, 8s, 16s
```

#### Fetching/Pulling
```bash
# Prefer specific branch fetching
git fetch origin <branch-name>
git pull origin <branch-name>

# Same retry logic applies for network failures
```

#### Commit Guidelines
- **Format:** Use conventional commits (feat:, fix:, docs:, refactor:, test:, chore:)
- **Messages:** Clear, descriptive, focusing on "why" rather than "what"
- **Scope:** Keep commits atomic and focused
- **Examples:**
  ```
  feat: add user authentication module
  fix: resolve race condition in data processing
  docs: update API documentation for v2 endpoints
  refactor: simplify error handling logic
  test: add unit tests for authentication flow
  ```

### Pull Request Process

1. **Create PR from feature branch**
2. **Include:**
   - Clear description of changes
   - Testing performed
   - Breaking changes (if any)
   - Related issue numbers
3. **Wait for review**
4. **Address feedback**
5. **Merge when approved**

---

## Key Conventions

### Code Style

*Update as the project establishes coding standards:*

- **Language Version:** TBD
- **Formatter:** TBD (Prettier, Black, rustfmt, etc.)
- **Linter:** TBD (ESLint, Pylint, Clippy, etc.)
- **Indentation:** TBD (2 spaces, 4 spaces, tabs)
- **Line Length:** TBD (80, 100, 120 characters)

### Naming Conventions

*Document naming patterns:*

- **Files:** TBD (kebab-case, snake_case, PascalCase)
- **Functions:** TBD (camelCase, snake_case)
- **Classes:** TBD (PascalCase)
- **Constants:** TBD (SCREAMING_SNAKE_CASE)
- **Variables:** TBD (camelCase, snake_case)

### Error Handling

*Document error handling patterns:*

- Error types and hierarchy
- Logging conventions
- Error messages format
- Recovery strategies

### Documentation Standards

- **Inline Comments:** When to use, format, level of detail
- **Docstrings/JSDoc:** Required for public APIs
- **README:** Keep updated with major changes
- **CHANGELOG:** Document version changes

---

## AI Assistant Guidelines

### General Principles

1. **Read Before Writing**
   - Always use Read tool before editing existing files
   - Never use Write on existing files without reading first

2. **Prefer Editing Over Creating**
   - Edit existing files rather than creating new ones
   - Only create new files when absolutely necessary

3. **No Unnecessary Documentation**
   - Don't create documentation files unless requested
   - Don't add markdown files proactively

4. **Security First**
   - Watch for: Command injection, XSS, SQL injection, OWASP Top 10
   - Immediately fix any security vulnerabilities discovered
   - Never commit secrets (.env files, credentials, API keys)

5. **Use Specialized Tools**
   - Read instead of cat/head/tail
   - Edit instead of sed/awk
   - Write instead of echo/heredoc
   - Grep instead of grep/rg commands
   - Glob instead of find/ls

### Task Management

Use TodoWrite tool for:
- Complex multi-step tasks (3+ steps)
- Non-trivial tasks requiring planning
- Multiple related tasks
- Tracking implementation progress

Don't use TodoWrite for:
- Single straightforward tasks
- Trivial operations
- Purely conversational interactions

### Communication Style

- **Concise:** Short, direct responses
- **No Emojis:** Unless explicitly requested
- **Technical:** Focus on facts and problem-solving
- **Objective:** Prioritize accuracy over validation
- **Markdown:** Use GitHub-flavored markdown for formatting

### Code References

When referencing code, use the pattern:
```
file_path:line_number
```

Example: "The authentication logic is in src/auth/login.ts:142"

### Parallel Operations

- Run independent operations in parallel when possible
- Use multiple tool calls in a single message for efficiency
- Sequential operations only when dependencies exist

---

## Common Tasks

### Setting Up Development Environment

```bash
# Clone the repository
git clone <repo-url>
cd Claude

# Install dependencies (update when project uses specific tools)
# npm install
# pip install -r requirements.txt
# cargo build
# etc.
```

### Running Tests

```bash
# Update when testing framework is established
# npm test
# pytest
# cargo test
# etc.
```

### Building the Project

```bash
# Update when build process is established
# npm run build
# python setup.py build
# cargo build --release
# etc.
```

### Running the Application

```bash
# Update when application entry point is established
# npm start
# python main.py
# cargo run
# etc.
```

### Code Quality Checks

```bash
# Linting (update when linter is configured)
# npm run lint
# pylint src/
# cargo clippy
# etc.

# Formatting (update when formatter is configured)
# npm run format
# black .
# cargo fmt
# etc.
```

---

## Technology Stack

### Core Technologies
*Update as technologies are adopted:*

- **Language:** TBD
- **Framework:** TBD
- **Database:** TBD
- **API:** TBD

### Development Tools
*Document development dependencies:*

- **Package Manager:** TBD
- **Build Tool:** TBD
- **Testing Framework:** TBD
- **CI/CD:** TBD

### External Dependencies
*List major third-party libraries and their purposes*

---

## Testing Strategy

### Test Types

*Document testing approach:*

- **Unit Tests:** Coverage requirements, location, naming
- **Integration Tests:** Scope, environment setup
- **End-to-End Tests:** Critical user flows
- **Performance Tests:** Benchmarks, thresholds

### Test Organization

```
# Update when test structure is established
tests/
├── unit/
├── integration/
└── e2e/
```

### Running Specific Tests

```bash
# Examples to update when testing is configured
# npm test -- --grep "authentication"
# pytest tests/test_auth.py
# cargo test auth
```

---

## Deployment

### Environments

*Document deployment environments:*

- **Development:** Local development
- **Staging:** Pre-production testing
- **Production:** Live environment

### Deployment Process

*Update when deployment pipeline is established:*

1. Code review and approval
2. Automated tests pass
3. Build artifacts
4. Deploy to staging
5. Smoke tests
6. Deploy to production
7. Monitor

### Environment Variables

*Document required environment variables:*

```bash
# Example - update as needed
# DATABASE_URL=
# API_KEY=
# SECRET_KEY=
# etc.
```

---

## Troubleshooting

### Common Issues

#### Git Push Failures (403 Error)

**Symptom:** Push rejected with 403 HTTP code

**Cause:** Branch name doesn't match required pattern

**Solution:**
- Ensure branch starts with `claude/`
- Ensure branch ends with correct session ID
- Use: `claude/claude-md-{identifier}-{session-id}`

#### Network Failures

**Symptom:** Git operations timeout or fail

**Solution:**
- Retry up to 4 times
- Use exponential backoff: 2s, 4s, 8s, 16s
- Check network connectivity

### Debug Mode

*Document how to enable verbose logging/debugging:*

```bash
# Update when debugging tools are available
# DEBUG=* npm start
# python -v main.py
# RUST_LOG=debug cargo run
```

### Logs Location

*Document where to find logs:*

- Application logs: TBD
- Error logs: TBD
- Access logs: TBD

---

## Contributing

### For AI Assistants

When working on this repository:

1. **Always check this file first** for current conventions
2. **Update this file** when new patterns or conventions are established
3. **Follow the branch naming convention** strictly
4. **Use the TodoWrite tool** for complex tasks
5. **Commit with clear messages** using conventional commit format
6. **Test before committing** whenever possible
7. **Never commit secrets** or sensitive data

### For Human Developers

*Add guidelines for human contributors as the project develops*

---

## Additional Resources

### Documentation Links
*Add relevant documentation:*

- API Documentation: TBD
- Architecture Diagrams: TBD
- Design Documents: TBD

### External References
*Add helpful external resources:*

- Framework Documentation: TBD
- Best Practices: TBD
- Tutorial Links: TBD

---

## Changelog

### 2025-11-15
- Initial CLAUDE.md creation
- Repository setup
- Established branch naming convention
- Created documentation structure template

---

## Notes for Future Updates

This file should be updated whenever:
- New conventions are established
- Project structure changes
- New tools or frameworks are adopted
- Common issues are discovered
- Workflows are modified

Keep this file as the single source of truth for AI assistants working with this codebase.
