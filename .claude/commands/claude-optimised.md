# Claude Optimised

> Adapted from the [claude-optimised](https://github.com/openclaw/skills/tree/main/skills/hexnickk/claude-optimised/SKILL.md) OpenClaw skill.

Guide for writing and optimizing `CLAUDE.md` files. Use this when asked to create, review, or improve a project's `CLAUDE.md`.

## Core Principle: Less Is More

A long `CLAUDE.md` means Claude ignores half of it. Critical rules get buried in noise.

**For every line, ask:** "Would removing this cause Claude to make mistakes?"
- If no → delete it
- If Claude already does it correctly → delete it

## What to Include

### Essential (High Value)

| Section | Example |
|---------|---------|
| Project context | "Next.js e-commerce app with Stripe" (1 line) |
| Build/test commands | `npm run test`, `pnpm build` |
| Critical gotchas | "Never modify auth.ts directly" |
| Non-obvious conventions | "Use `vi` for state, not `useState`" |
| Domain terminology | "PO = Purchase Order, not Product Owner" |

### Include Only If Non-Standard

- Branch naming (if not `feature/`, `fix/`)
- Commit format (if not conventional commits)
- Sensitive files to avoid modifying

### Do NOT Include

- Things Claude already knows (general coding practices)
- Obvious patterns (detectable from existing code)
- Lengthy explanations (be terse)
- Aspirational rules (only real problems you've actually hit)

## Recommended Structure

```markdown
# Project Name

One-line description.

## Commands
- Test: `npm test`
- Build: `npm run build`
- Lint: `npm run lint`

## Code Style
- [Only non-obvious conventions]

## Architecture
- [Brief, only if complex]

## IMPORTANT
- [Critical warnings — use sparingly]
```

## Formatting Rules

- **Bullet points** over paragraphs
- **Markdown headings** to separate modules (prevents instruction bleed)
- **Specific** over vague: "2-space indent" not "format properly"
- **IMPORTANT / YOU MUST** for critical rules — use sparingly or the emphasis is lost

## File Placement

| Location | Scope |
|----------|-------|
| `~/.claude/CLAUDE.md` | All sessions (global user preferences) |
| `./CLAUDE.md` | Project root — share via git with the team |
| `./subdir/CLAUDE.md` | Loaded when Claude is working in that subdirectory |
| `.claude/rules/*.md` | Auto-loaded as project memory |

## Optimization Checklist

Before finalizing a `CLAUDE.md`:
- [ ] Under 50 lines? (ideal target)
- [ ] Every line solves a real problem you've encountered?
- [ ] No redundancy across `CLAUDE.md` locations?
- [ ] No instructions Claude follows correctly by default anyway?
- [ ] Tested by observing whether Claude's behavior actually changes?

## Anti-Patterns

| Don't | Why |
|-------|-----|
| 200+ line `CLAUDE.md` | Gets ignored |
| "Write clean code" | Claude knows this |
| Duplicate rules across files | Wastes context, causes conflicts |
| Theoretical concerns | Only add rules for real, observed problems |
| Long prose explanations | Use bullet points |

## Example: Minimal Effective CLAUDE.md

```markdown
# MyApp

React Native app with Expo. Backend is Supabase.

## Commands
- `pnpm test` — run tests
- `pnpm ios` — run iOS simulator

## Style
- Prefer Zustand over Context
- Use `clsx` for conditional classes

## IMPORTANT
- NEVER commit .env files
- Auth logic lives in src/lib/auth.ts only
```

~15 lines. Covers what Claude can't infer from the codebase. Nothing more.

## Maintenance

- Use `/init` as a starting point, then prune aggressively
- Every few weeks: ask Claude "Review this CLAUDE.md and suggest removals"
- When Claude misbehaves: add one specific rule
- When Claude ignores rules: the file is too long — prune other content first
