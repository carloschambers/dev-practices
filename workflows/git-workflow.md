# Git Workflow Guide for AI-First Development

A practical guide to maintaining clean git practices while learning to code with AI assistance.

---

## Table of Contents
- [Core Concepts](#core-concepts)
- [Daily Workflow](#daily-workflow)
- [Commit Best Practices](#commit-best-practices)
- [Working with AI](#working-with-ai)
- [Common Scenarios](#common-scenarios)
- [Troubleshooting](#troubleshooting)
- [Quick Reference](#quick-reference)

---

## Core Concepts

### What is Git?
Git is a version control system that tracks changes to your code over time. Think of it as creating save points in a video game - you can always go back to a previous working state.

### Key Terms
- **Repository (repo)**: A project tracked by git
- **Commit**: A snapshot of your code at a specific point in time
- **Staging area**: Changes you've marked to include in the next commit
- **Branch**: A separate line of development
- **Remote**: A version of your repository hosted online (GitHub, GitLab, etc.)

### Why Clean Git Matters
1. **Safety net**: Easy to undo mistakes or revert changes
2. **Collaboration**: Teammates can understand what you did and why
3. **Debugging**: Find exactly when and where bugs were introduced
4. **Documentation**: Commit history tells the story of your project
5. **Confidence**: Experiment freely knowing you can always roll back

---

## Daily Workflow

### Starting Your Day
```bash
# 1. Check current status
git status

# 2. Get latest changes from team
git pull

# 3. Verify you're on the right branch
git branch

# 4. Start coding!
```

### During Development
```bash
# Check what changed
git status

# See detailed changes
git diff

# Stage specific files
git add src/feature.js

# Or stage all changes
git add .

# Commit with clear message
git commit -m "feat: add user profile display"

# Push to remote
git push
```

### End of Day
```bash
# Make sure all work is committed
git status

# Push your commits
git push

# Review what you did today
git log --oneline --since="1 day ago"
```

---

## Commit Best Practices

### The Golden Rules

1. **Commit early, commit often**
   - Small commits are better than large ones
   - Commit when you complete a logical unit of work
   - Don't wait until end of day

2. **One commit = One logical change**
   - Fix a bug? One commit.
   - Add a feature? Could be one commit or several, depending on size
   - Refactor code? Separate commit from feature work

3. **Write clear commit messages**
   - First line: Brief summary (50 chars or less)
   - Describe WHAT changed and WHY
   - Use present tense: "Add feature" not "Added feature"

4. **Test before committing**
   - Make sure code runs
   - Check for errors
   - Run tests if you have them
   - Never commit broken code

5. **Don't commit secrets**
   - No API keys, passwords, tokens
   - No .env files with real credentials
   - Use .gitignore to exclude sensitive files

### Conventional Commit Messages

Use this format for clarity:
```
[type]: [clear description]

Types:
- feat:     New feature
- fix:      Bug fix
- refactor: Code restructuring (no behavior change)
- test:     Adding or updating tests
- docs:     Documentation changes
- style:    Formatting, whitespace (no code change)
- chore:    Maintenance tasks, dependencies
```

**Examples:**
```bash
git commit -m "feat: add user registration form"
git commit -m "fix: resolve login button alignment on mobile"
git commit -m "refactor: extract validation logic into separate module"
git commit -m "test: add unit tests for authentication"
git commit -m "docs: update API endpoint documentation"
git commit -m "chore: upgrade React to v18"
```

### What Makes a Good Commit?

✅ **Good Commits:**
```
feat: add password reset functionality
fix: prevent duplicate form submissions
refactor: simplify date formatting logic
test: add edge case tests for user input validation
```

❌ **Bad Commits:**
```
fix stuff
updates
WIP
changes
asdfasdf
```

---

## Working with AI

### AI-First Development Principles

1. **Request commit-sized work**
   - ❌ "Build a complete authentication system"
   - ✅ "Create just the login form component first"

2. **Ask AI to break down features**
   ```
   "Let's build this in steps. What should be the first commit?"
   ```

3. **Get AI help with commit messages**
   ```
   "What's a good conventional commit message for these changes?"
   ```

4. **Use AI as your git coach**
   ```
   "Review my changes. Should this be multiple commits?"
   ```

### Pre-Commit AI Review Checklist

Before committing AI-generated code, ask:

1. **"Explain this code to me"**
   - Make sure you understand what it does
   - Ask about any unclear parts

2. **"Are there any security concerns?"**
   - Check for SQL injection, XSS, etc.
   - Verify input validation

3. **"What edge cases should I test?"**
   - Think about error scenarios
   - Test before committing

4. **"Should this be split into multiple commits?"**
   - Check if too many things changed
   - Separate concerns if needed

### Working in Small Increments

```
Session start:
You: "Let's add a shopping cart feature. Break this into commits."

AI: "Here's the plan:
1. Create cart data structure and state
2. Add 'Add to Cart' button functionality
3. Display cart contents
4. Implement quantity updates
5. Add remove from cart feature

Let's start with #1..."

[Complete #1]

You: "Works! What should I commit?"

AI: "Commit: 'feat: add shopping cart state management'
Then we'll do #2..."
```

---

## Common Scenarios

### Scenario 1: Made Too Many Changes

**Problem**: You've edited 20 files without committing.

**Solution**: Organize into logical commits
```bash
# Stage and commit related changes separately
git add src/auth/login.js src/auth/login.css
git commit -m "feat: add login form"

git add src/auth/register.js src/auth/register.css
git commit -m "feat: add registration form"

git add tests/auth.test.js
git commit -m "test: add authentication tests"
```

### Scenario 2: Committed Too Soon

**Problem**: Just committed but realized you forgot something.

**Solution**: Amend the last commit (only if you haven't pushed!)
```bash
# Make the additional changes
git add forgotten-file.js

# Amend the previous commit
git commit --amend --no-edit

# Or change the message
git commit --amend -m "feat: add complete login feature"
```

⚠️ **Never amend commits you've already pushed!**

### Scenario 3: Need to Undo Changes

**Undo uncommitted changes to a file:**
```bash
git restore filename.js
```

**Undo last commit (keep changes):**
```bash
git reset HEAD~1
```

**Undo last commit (discard changes):**
```bash
git reset --hard HEAD~1
```

⚠️ **Be very careful with `--hard` - it deletes your work!**

### Scenario 4: Accidentally Committed Secrets

**Immediate fix:**
```bash
# Remove from last commit
git rm --cached .env
git commit --amend -m "Previous commit message"

# Add to .gitignore
echo ".env" >> .gitignore
git add .gitignore
git commit -m "chore: add .env to gitignore"
```

If already pushed, you may need to rotate the credentials.

### Scenario 5: Working on Risky Changes

**Solution**: Use a branch
```bash
# Create new branch for experiment
git checkout -b experiment-new-approach

# Make changes freely
# ... commit, commit, commit ...

# If it works:
git checkout main
git merge experiment-new-approach

# If it doesn't work:
git checkout main
git branch -D experiment-new-approach  # Delete the branch
```

---

## Troubleshooting

### "Nothing to commit, working tree clean"
✅ Good! This means all changes are committed.

### "Your branch is ahead of 'origin/main' by X commits"
You have local commits not pushed yet. Run `git push`.

### "Your branch is behind 'origin/main' by X commits"
Remote has changes you don't. Run `git pull`.

### "Merge conflict"
Two people edited the same file. Git needs your help:
1. Open the conflicted files
2. Look for `<<<<<<<`, `=======`, `>>>>>>>` markers
3. Decide which changes to keep
4. Remove the markers
5. `git add` the resolved files
6. `git commit`

### "Detached HEAD state"
You're not on a branch. Create a branch or checkout an existing one:
```bash
git checkout main
```

---

## Quick Reference

### Essential Commands

| Command | What It Does |
|---------|-------------|
| `git status` | Show what's changed |
| `git add <file>` | Stage a file for commit |
| `git add .` | Stage all changes |
| `git commit -m "msg"` | Create a commit |
| `git push` | Upload commits to remote |
| `git pull` | Download commits from remote |
| `git log` | View commit history |
| `git log --oneline` | Compact commit history |
| `git diff` | See unstaged changes |
| `git diff --staged` | See staged changes |
| `git restore <file>` | Undo changes to a file |
| `git branch` | List branches |
| `git checkout -b <name>` | Create new branch |
| `git checkout <name>` | Switch to branch |
| `git merge <branch>` | Merge branch into current |

### Checking Your Work

**See what you're about to commit:**
```bash
git diff --staged
```

**Review recent commits:**
```bash
git log --oneline -5
```

**See changes in last commit:**
```bash
git show
```

### .gitignore Essentials

Create a `.gitignore` file in your repo root:
```
# Dependencies
node_modules/
venv/
__pycache__/

# Environment variables
.env
.env.local
*.env

# IDE
.vscode/
.idea/
*.swp

# OS files
.DS_Store
Thumbs.db

# Build outputs
dist/
build/
*.log
```

---

## Weekly Review Practice

Every Friday, review your git habits:

```bash
# See this week's commits
git log --oneline --since="1 week ago"

# Ask yourself:
# - Are my commit messages clear?
# - Did I commit too much in one go?
# - Are commits too small/frequent?
# - Did I test before committing?
# - What can I improve next week?
```

---

## Learning Resources

- **Git Documentation**: https://git-scm.com/doc
- **GitHub Git Guides**: https://github.com/git-guides
- **Interactive Git Learning**: https://learngitbranching.js.org/
- **Git Cheat Sheet**: https://education.github.com/git-cheat-sheet-education.pdf

---

## Final Tips for AI-First Developers

1. **The AI will match your discipline** - Set high standards and hold yourself to them
2. **Commits are cheap** - When in doubt, commit more rather than less
3. **Your git history is your portfolio** - Clean commits demonstrate professionalism
4. **Practice makes permanent** - Build good habits now, they'll serve you forever
5. **Use git to enable experimentation** - Commit working states, then try bold changes
6. **Review before pushing** - `git log` shows what you're sharing with the world

---

**Remember**: Git is your safety net. The better your git hygiene, the more confidently you can experiment with AI-generated code. Commit early, commit often, and always know you can go back!

---

*Created: 2025-12-16*
*For use with Claude Code's /git-workflow skill*
*Or any other LLM like Gemini Code Assist or Open AI Codex"
