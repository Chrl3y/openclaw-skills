# Git Workflows

> Adapted from the [git-workflows](https://github.com/openclaw/skills/tree/main/skills/gitgoodordietrying/git-workflows/SKILL.md) OpenClaw skill.

Advanced git operations for real-world development. Use this command when you need help with interactive rebase, bisect, worktrees, reflog recovery, subtrees, submodules, sparse checkout, conflict resolution, or monorepo patterns.

## When to Use

- Cleaning up commit history before merging (interactive rebase)
- Finding which commit introduced a bug (bisect)
- Working on multiple branches simultaneously (worktree)
- Recovering lost commits or undoing mistakes (reflog)
- Managing shared code across repos (subtree/submodule)
- Resolving complex merge conflicts
- Cherry-picking commits across branches or forks
- Working with large monorepos (sparse checkout)

## Interactive Rebase

### Squash, reorder, edit commits

```bash
# Rebase last 5 commits interactively
git rebase -i HEAD~5

# Rebase onto main (all commits since diverging)
git rebase -i main
```

Commands available in the editor:
```
pick   = use commit as-is
reword = use commit but edit the message
edit   = stop after this commit to amend it
squash = merge into previous commit (keep both messages)
fixup  = merge into previous commit (discard this message)
drop   = remove the commit entirely
```

### Autosquash

```bash
# Commit a fix referencing the target commit
git commit --fixup=a1b2c3d

# Later rebase with autosquash
git rebase -i --autosquash main
```

### Abort or continue

```bash
git rebase --abort      # Cancel and restore original state
git rebase --continue   # Continue after resolving conflicts
git rebase --skip       # Skip the current commit and continue
```

## Bisect (Find the Bug)

```bash
git bisect start
git bisect bad                 # Current commit has the bug
git bisect good v1.2.0         # Known-good commit
# Git checks out a middle commit — test it, then mark good or bad
git bisect good                # or: git bisect bad
# Repeat until git identifies the exact commit
git bisect reset               # Done — return to original branch

# Automated bisect with a test script
git bisect run ./test-for-bug.sh
```

## Worktree (Parallel Branches)

```bash
# Add a worktree for an existing branch
git worktree add ../myproject-hotfix hotfix/urgent-fix

# Add a worktree with a new branch
git worktree add ../myproject-feature -b feature/new-thing

# List / remove worktrees
git worktree list
git worktree remove ../myproject-hotfix
git worktree prune
```

## Reflog (Recovery)

```bash
# See all HEAD movements
git reflog

# Recover from a bad rebase
git reflog
git reset --hard HEAD@{5}   # Go back to pre-rebase state

# Recover a deleted branch
git branch recovered-branch <commit-hash>
```

## Cherry-Pick

```bash
git cherry-pick abc123                # Single commit
git cherry-pick abc123 def456         # Multiple commits
git cherry-pick abc123..ghi789        # Range (exclusive..inclusive)
git cherry-pick --no-commit abc123    # Stage only, don't commit
```

## Subtree vs Submodule

```bash
# Subtree — copies code into your repo (simpler for collaborators)
git subtree add --prefix=lib/shared https://github.com/org/shared-lib.git main --squash
git subtree pull --prefix=lib/shared https://github.com/org/shared-lib.git main --squash

# Submodule — pointer to another repo at a specific commit
git submodule add https://github.com/org/shared-lib.git lib/shared
git submodule update --init --recursive   # After cloning
git submodule update --remote             # Update to latest
```

**When to use which:**
- **Subtree**: Shared library, vendor code, infrequent upstream changes. No special commands for cloners.
- **Submodule**: Large dependency, independent release cycle, many contributors.

## Sparse Checkout (Monorepo)

```bash
git sparse-checkout init --cone
git sparse-checkout set packages/my-app packages/shared-lib
git sparse-checkout list

# Fastest for huge repos — partial clone + sparse checkout
git clone --filter=blob:none --sparse https://github.com/org/monorepo.git
cd monorepo
git sparse-checkout set packages/my-service
```

## Conflict Resolution

```bash
# Accept current branch (ours)
git checkout --ours path/to/file.ts && git add path/to/file.ts

# Accept incoming branch (theirs)
git checkout --theirs path/to/file.ts && git add path/to/file.ts

# See three-way diff
git diff --cc path/to/file.ts

# Rerere — auto-reuse recorded conflict resolutions
git config --global rerere.enabled true
```

## Stash Patterns

```bash
git stash push -m "WIP: auth refactor"   # Named stash
git stash push -u -m "with untracked"    # Include untracked files
git stash push -- src/auth.ts            # Specific files only
git stash list
git stash pop                             # Apply and remove
git stash apply stash@{2}                # Apply specific stash
git stash branch new-feature stash@{0}  # Create branch from stash
```

## Blame and Log Archaeology

```bash
git blame src/auth.ts                    # Who changed each line
git blame -L 50,70 src/auth.ts          # Specific line range
git log -S "functionName" --oneline     # When was this added/removed?
git log -G "TODO.*hack" --oneline       # Regex search through history
git log --follow --oneline -- src/file  # Follow through renames
git show abc123                          # Show a specific commit's diff
```

## Tips

- `git rebase -i` is the most useful advanced git command — learn it first.
- Never rebase commits already pushed to a shared branch.
- `git reflog` is your safety net — lost commits are almost always recoverable within 90 days.
- Enable `rerere` globally so you never resolve the same conflict twice.
- `git log -S "string"` (pickaxe) is the fastest way to find when code was added or removed.
