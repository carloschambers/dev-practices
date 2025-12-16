# Git Workflow Coach Skill

This skill helps you maintain clean, disciplined git practices while doing AI-first software development.

## Usage

Invoke this skill at the start of a coding session:

```
/git-workflow
```

Once activated, Claude will:
- Break work into small, committable steps
- Remind you to commit at logical checkpoints
- Help write clear conventional commit messages
- Review changes before commits
- Warn about messy or oversized commits
- Guide you through proper git workflow

## When to Use

- **Start of any coding session** - Sets the tone for disciplined workflow
- **When working on features** - Get help breaking work into commits
- **Mid-session** - If things get messy, reinvoke to get back on track
- **Learning git** - Turn Claude into your git coach

## Example Session

```
You: /git-workflow
You: Let's add user authentication

Claude: Great! Let's break this into commits:
1. Create user model and schema
2. Add registration endpoint
3. Add login endpoint
4. Add password hashing
5. Add JWT token generation

Let's start with step 1 - just the user model...

[provides code]

Claude: Test this. If it works, commit with:
"feat: add user model with validation schema"

Then we'll move to step 2.
```

## Companion Resource

See `~/docs/git-workflow-guide.md` for a comprehensive reference guide with commands, examples, and troubleshooting tips.

## Customization

Edit `skill.md` to adjust:
- Commit size limits
- Commit message format
- Workflow rules
- Reminder frequency
