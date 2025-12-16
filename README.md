# Dev Practices

My personal development practices, workflows, and standards for building software with AI assistance.

## Philosophy

As an AI-first developer, I believe in:

- **Disciplined workflows** - Clear processes prevent chaos when working at AI speed
- **Learning in public** - Document practices to solidify understanding
- **Continuous improvement** - Workflows evolve as I learn and grow
- **Quality over speed** - AI enables fast iteration; humans ensure quality
- **Intentional development** - Every commit, test, and decision is purposeful

## What's Inside

### Workflows

Comprehensive guides for key development processes:

- **[Git Workflow](workflows/git-workflow.md)** - Clean version control practices for AI-first development

**Project Planning** (choose your approach):
- **[Lightweight Planning](workflows/lightweight-project-planning.md)** - Streamlined planning for learning projects, prototypes, and exploration (AICE-style)
- **[Comprehensive Planning](workflows/project-planning.md)** - Detailed planning for production apps, client work, and complex projects

**Coming Soon:**
- **Software Development** - Best practices for writing maintainable code
- **Testing Practices** - Comprehensive testing strategies

### Templates

Reusable templates for common development needs:

- Pull request templates
- Issue templates
- Project setup checklists
- .gitignore templates

### Skills

Claude Code skills that implement these workflows:

- **[git-workflow](skills/git-workflow/)** - Git coaching assistant
- More coming soon as workflows are documented

### Tools

Scripts and utilities to support development workflows.

## Using This Repo

### For Yourself

**Clone to any machine:**
```bash
git clone <your-repo-url> ~/dev-practices
```

**Reference workflows:**
```bash
# Quick lookup
cat ~/dev-practices/workflows/git-workflow.md

# Or open in your editor
code ~/dev-practices/workflows/
```

**Install Claude Code skills:**

Skills are copied here for documentation, but must live in `~/.claude/skills/` to work.

After cloning this repo, copy skills:
```bash
cp -r ~/dev-practices/skills/* ~/.claude/skills/
```

Or create symlinks for auto-sync (advanced):
```bash
ln -s ~/dev-practices/skills/git-workflow ~/.claude/skills/git-workflow
```

### For Projects

Reference these practices in project documentation:

```markdown
## Development Practices

This project follows the workflows documented in [dev-practices](link).

See: [Git Workflow](link) | [Testing Practices](link)
```

### For Teams

Share practices with teammates or use as a starting point for team standards.

## Structure

```
dev-practices/
├── README.md                          # This file
├── workflows/                         # Process documentation
│   ├── git-workflow.md               # Version control practices
│   ├── lightweight-project-planning.md  # Learning/prototype planning
│   ├── project-planning.md           # Production planning
│   ├── software-development.md       # (coming soon)
│   └── testing-practices.md          # (coming soon)
├── templates/                         # Reusable templates
│   ├── pull-request-template.md
│   ├── project-setup-checklist.md
│   └── .gitignore-templates/
├── skills/                            # Claude Code skills (mirrored)
│   └── git-workflow/
└── tools/                             # Automation scripts
    └── scripts/
```

## Workflow Status

| Workflow | Status | Description |
|----------|--------|-------------|
| Git Workflow | ✅ Complete | Version control best practices |
| Lightweight Project Planning | ✅ Complete | Streamlined planning for learning & prototypes |
| Comprehensive Project Planning | ✅ Complete | Detailed planning for production projects |
| Software Development | 📝 Planned | Code quality and architecture |
| Testing Practices | 📝 Planned | Comprehensive testing strategies |
| Code Review | 📝 Planned | Reviewing code effectively |
| AI Prompting | 📝 Planned | Working effectively with AI |
| Debugging | 📝 Planned | Systematic debugging process |

## Contributing to This Repo

This is a personal repo, but if you're me from the future:

### Adding a New Workflow

1. Create `workflows/[topic].md` with comprehensive guide
2. Consider creating a corresponding Claude Code skill
3. Update this README with status and description
4. Commit with: `feat: add [topic] workflow guide`

### Updating Practices

1. Edit the relevant workflow document
2. Update skill if applicable (and copy back to `~/.claude/skills/`)
3. Commit with: `docs: update [topic] workflow - [what changed]`

### Versioning Philosophy

- Keep commit history clean to track evolution of practices
- Tag major milestone versions (e.g., `v1.0-first-job`, `v2.0-senior-dev`)
- Don't delete old practices; document why they changed

## Learning Resources

External resources that inform these practices:

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://github.com/git-guides)
- [Conventional Commits](https://www.conventionalcommits.org/)
- More added as workflows are created

## Changelog

### 2025-12-16 - Initial Setup
- Created repo structure
- Added Git Workflow guide (comprehensive, AI-first focused)
- Created git-workflow Claude Code skill
- Added Comprehensive Project Planning workflow
- Added Lightweight Project Planning workflow (AICE-inspired)
- Established dual planning approaches: learning vs. production

## License

MIT - Feel free to fork and adapt for your own use.

---

**Remember**: These practices are living documents. They should evolve as you learn, but always document *why* practices change. Your future self will thank you.

*Last updated: 2025-12-16*
