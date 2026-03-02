# Debug Pro

> Adapted from the [debug-pro](https://github.com/openclaw/skills/tree/main/skills/cmanfre7/debug-pro/SKILL.md) OpenClaw skill.

Systematic debugging methodology with language-specific commands. Use this when you're stuck on a bug and need a structured approach to find and fix it.

## The 7-Step Debugging Protocol

1. **Reproduce** — Get it to fail consistently. Document exact steps, inputs, and environment.
2. **Isolate** — Narrow scope. Comment out code, use binary search, check recent commits with `git bisect`.
3. **Hypothesize** — Form a specific, testable theory about the root cause.
4. **Instrument** — Add targeted logging, breakpoints, or assertions. Don't guess — measure.
5. **Verify** — Confirm the root cause. If the hypothesis was wrong, return to step 3.
6. **Fix** — Apply the minimal correct fix. Resist the urge to refactor while debugging.
7. **Regression Test** — Write a test that catches this exact bug. Verify it passes.

## Language-Specific Debugging

### JavaScript / TypeScript

```bash
# Node.js inspector (attach Chrome DevTools at chrome://inspect)
node --inspect-brk app.js

# Structured logging
console.log(JSON.stringify(obj, null, 2))
console.trace('Call stack here')
console.time('label'); /* code */ console.timeEnd('label')
```

### Python

```bash
# Built-in debugger
python -m pdb script.py

# Inline breakpoint (Python 3.7+)
breakpoint()

# Profile
python -m cProfile -s cumulative script.py
```

### Swift / LLDB

```bash
lldb ./MyApp
(lldb) breakpoint set --name main
(lldb) run
(lldb) po myVariable
```

### CSS / Layout

```css
/* Visualize all boxes */
* { outline: 1px solid red !important; }
```

### Network

```bash
# Verbose HTTP request
curl -v https://api.example.com/endpoint

# DNS
dig example.com

# What's on this port?
lsof -i :3000
```

### Git Bisect (find the commit that broke things)

```bash
git bisect start
git bisect bad              # Current commit is broken
git bisect good abc1234     # Known good commit
# Git checks out middle commit — test, then:
git bisect good  # or  git bisect bad
# Repeat until root cause commit is identified
git bisect reset
```

## Common Error Patterns

| Error | Likely Cause | Fix |
|-------|-------------|-----|
| `Cannot read property of undefined` | Missing null check or wrong data shape | Add optional chaining (`?.`) or validate data |
| `ENOENT` | File/directory doesn't exist | Check path, create directory, use `existsSync` |
| `CORS error` | Backend missing CORS headers | Add CORS middleware with correct origins |
| `Module not found` | Missing dependency or wrong import path | `npm install`, check tsconfig paths |
| `Hydration mismatch` (React) | Server/client render different HTML | Ensure consistent rendering, use `useEffect` for client-only |
| `Segmentation fault` | Memory corruption, null pointer | Check array bounds, pointer validity |
| `Connection refused` | Service not running on expected port | Check if service is up, verify port/host |
| `Permission denied` | File/network permission issue | Check chmod, firewall, sudo |

## Quick Diagnostic Commands

```bash
# What's using this port?
lsof -i :PORT

# List running processes matching a name
ps aux | grep PROCESS

# Disk space
df -h

# System resource usage
top -l 1 | head -10
```

## Instructions for Claude Code

When a user reports a bug or asks for help debugging:
1. Start by asking them to reproduce it consistently if they haven't already
2. Help isolate by reading the relevant code and narrowing the suspect area
3. Form a hypothesis and explain it to the user
4. Suggest specific instrumentation (log statements, assertions) to verify
5. Confirm root cause before applying a fix
6. Apply the **minimal** correct fix — don't refactor unrelated code
7. Propose or write a regression test for the bug
