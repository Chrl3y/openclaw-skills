# Conventional Commits

> Adapted from the [conventional-commits](https://github.com/openclaw/skills/tree/main/skills/bastos/conventional-commits/SKILL.md) OpenClaw skill.

Format commit messages using the [Conventional Commits](https://www.conventionalcommits.org/) specification. When asked to commit or write a commit message, always use this format.

## Core Structure

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

## Commit Types

| Type | When to Use |
|------|-------------|
| `feat` | A new feature (triggers MINOR version bump) |
| `fix` | A bug fix (triggers PATCH version bump) |
| `docs` | Documentation only changes |
| `style` | Formatting, missing semicolons, etc. (no logic change) |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `perf` | A code change that improves performance |
| `test` | Adding or correcting tests |
| `build` | Changes to build system or external dependencies |
| `ci` | Changes to CI configuration files and scripts |
| `chore` | Other changes that don't modify src or test files |
| `revert` | Reverts a previous commit |

## Rules

- Use **imperative mood**: "add feature" not "added feature"
- Keep the description **concise** (50–72 characters)
- **No capitalization** on the first letter of the description
- **No period** at the end of the description
- Scope is optional but provides useful context: `feat(auth): add OAuth2 login`

## Breaking Changes

Indicate breaking changes with `!` after the type/scope, or with a `BREAKING CHANGE:` footer. Breaking changes trigger a MAJOR version bump.

```
feat!: remove support for Node 14

BREAKING CHANGE: minimum supported Node version is now 18
```

## Examples

```
feat(api): add pagination to user list endpoint

fix: prevent race condition in session expiry handler

docs: update README with new installation steps

refactor(auth): extract token validation into utility function

test: add coverage for edge cases in date parser

chore: upgrade eslint to v9
```

## Common Mistakes to Avoid

- `Added new button` — wrong tense, missing type
- `Fix.` — period at end, too vague
- `FEAT: Big Update` — type should be lowercase, description too vague
- `fix: Fixed the bug that was causing issues` — wrong tense and vague

## Usage

When the user asks you to commit, write a commit message, or stage + commit changes:
1. Analyze the changes being committed
2. Pick the most appropriate type from the table above
3. Add a scope in parentheses if it improves clarity
4. Write a concise description in imperative mood
5. Add a body if the "why" isn't obvious from the description alone
6. Add `BREAKING CHANGE:` footer if any public APIs changed incompatibly
