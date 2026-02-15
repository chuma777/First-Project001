# AI Coding Agent Instructions

## Table of Contents

- [Project Status](#project-status)
- [Repository Structure](#repository-structure)
- [Development Approach](#development-approach)
  - [Getting Started](#getting-started)
  - [Code Organization](#code-organization)
  - [Development Workflows](#development-workflows)
- [Guidelines for AI Agents](#guidelines-for-ai-agents)
- [Best Practices](#best-practices)
- [Error Handling and Edge Cases](#error-handling-and-edge-cases)
- [Next Steps](#next-steps)

## Project Status

**First-Project001** is a newly initialized repository with a minimal footprint. These instructions will evolve as the project develops. Always check the latest commit for updates.

## Repository Structure

- **Root directory**: Contains project files and documentation
- **.git/**: Git version control metadata (do not modify directly)
- **README.md**: Project overview and setup instructions (expand as needed)
- **.github/**: GitHub-specific configurations and workflows

## Development Approach

### Getting Started

1. Review the `README.md` for current project context and setup instructions
2. Examine recent git logs using `git log --oneline -10` to understand development history and conventions
3. Ask for clarification on project goals before making significant changes
4. Ensure your development environment matches the project's requirements

### Code Organization

Follow these established patterns for maintainability:

- Organize files by feature or domain (e.g., `src/auth/`, `src/ui/`)
- Use clear, descriptive names for files and directories (e.g., `user-authentication.js` instead of `auth.js`)
- Document architectural decisions in dedicated markdown files within `docs/` directory
- Maintain consistent file extensions and naming conventions across the project

### Development Workflows

- **Branching**: Use descriptive branch names following the pattern `type/description` (e.g., `feature/add-user-auth`, `fix/login-validation-bug`, `docs/update-readme`)
- **Commits**: Write clear, atomic commit messages with a short summary and optional detailed description
- **Pull Requests**: Create PRs for all changes, include description of changes and any breaking changes
- **Testing**: Implement unit tests for new features; integration tests for workflows; follow TDD where applicable
- **Code Review**: All changes require review before merging to main branch

## Guidelines for AI Agents

- Always start by understanding the current state of the project through file exploration and git history
- Ask for clarification on ambiguous requirements rather than making assumptions
- Make incremental, reviewable changes with clear commit messages
- Keep documentation updated alongside code changes
- Prefer clarity and maintainability over clever optimizations
- Use version control effectively: commit frequently, push regularly
- Respect existing code style and patterns

## Best Practices

- Follow language-specific style guides (e.g., ESLint for JavaScript, PEP 8 for Python)
- Use meaningful variable and function names
- Add comments for complex logic, but prefer self-documenting code
- Implement proper error handling and logging
- Write modular, reusable code with single responsibility principle
- Use appropriate design patterns for common problems
- Keep dependencies minimal and up-to-date
- Document APIs and interfaces clearly

## Error Handling and Edge Cases

- Validate all inputs and handle invalid data gracefully
- Implement proper exception handling with meaningful error messages
- Consider edge cases: empty inputs, null values, network failures
- Add fallback mechanisms for critical operations
- Log errors appropriately for debugging without exposing sensitive information
- Test error scenarios thoroughly
- Provide user-friendly error messages in UI components

## Next Steps

As the project develops:

1. Add specific architecture documentation in `docs/architecture.md`
2. Document project-specific conventions and patterns in `docs/conventions.md`
3. Include comprehensive build, test, and deployment instructions in `README.md`
4. Reference key components and their responsibilities in `docs/components.md`
5. Set up CI/CD pipelines for automated testing and deployment
6. Implement monitoring and logging for production environments

---

**Last Updated**: February 15, 2026
