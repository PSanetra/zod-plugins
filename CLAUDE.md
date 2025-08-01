# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a monorepo for @anatine/zod-plugins, containing 5 packages that provide utilities for the Zod validation library. Uses Nx for monorepo management with workspaces for individual packages.

## Key Commands

### Core Development
- `npm test` - Run all tests
- `nx affected:test` - Run tests for affected packages only
- `nx affected:build` - Build affected packages
- `nx affected:lint` - Lint affected packages

### Individual Package Operations
- `nx build <package-name>` - Build specific package (e.g., `nx build zod-openapi`)
- `nx test <package-name>` - Test specific package
- `nx lint <package-name>` - Lint specific package

### Publishing & Versioning
- `nx affected:version` - Version affected packages (runs build first)
- `nx affected:publish` - Publish affected packages
- `nx affected:github` - Create GitHub releases

## Architecture

### Package Structure
All packages follow consistent structure:
- `src/index.ts` - Main entry point
- `src/lib/` - Core implementation
- Individual `package.json` with peer dependencies
- `project.json` - Nx project configuration
- TypeScript configurations (tsconfig.json, tsconfig.lib.json, tsconfig.spec.json)

### Core Packages
1. **@anatine/zod-openapi** - Converts Zod schemas to OpenAPI 3.0 SchemaObjects
2. **@anatine/zod-mock** - Generates mock data using faker.js for testing
3. **@anatine/zod-nestjs** - NestJS integration with Swagger patches
4. **@anatine/graphql-zod-validation** - GraphQL Code Generator plugin for validation
5. **@anatine/graphql-codegen-zod** - Alternative GraphQL Code Generator plugin

### Key Dependencies
- Zod (peer dependency across all packages)
- Nx for monorepo tooling
- TypeScript with consistent configuration
- Jest for testing
- ESLint for linting

### Nx Configuration
- Uses nx-cloud for caching
- Affected operations based on `main` branch
- Automatic dependency tracking between packages
- Conventional commits for versioning with @jscutlery/semver

## Testing Strategy
Each package uses Jest with individual configurations. Tests use `.spec.ts` naming convention and are co-located with source files in `src/lib/`.

## Development Workflow

### Before Committing
Always run these commands before committing changes:
1. `nx affected:lint` - Ensure code passes linting
2. `nx affected:test` - Ensure all tests pass
3. `nx affected:build` - Ensure packages build successfully

### Committing Changes
After completing a task and verifying code quality with the above commands, commit your changes. Use conventional commit format for automatic versioning.

#### Conventional Commit Format
Follow the conventional commit specification with concise messages:
- `feat:` - New features
- `fix:` - Bug fixes  
- `docs:` - Documentation changes
- `style:` - Code style changes (formatting, no logic changes)
- `refactor:` - Code refactoring without feature changes
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks, dependency updates
- `ci:` - CI/CD changes (skipped in versioning)

Example: `feat(zod-openapi): add union support`

## Code Quality Standards

### TypeScript & Linting
- Never disable ESLint rules or use `@ts-ignore`
- Never use `any` type - apply clean typing strategies instead
- Fix TypeScript errors properly with proper types
- Maintain strict type safety throughout codebase
- Address linting warnings, don't suppress them
- Never skip tests - fix them properly instead

### Output Conciseness
- Keep all output concise and to the point
- Commit messages should be brief but descriptive
- Avoid verbose explanations unless specifically requested