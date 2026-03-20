# CLAUDE.md — Awesome Claude Skills

This file documents the codebase structure, conventions, and workflows for AI assistants working in this repository.

## Repository Purpose

Awesome Claude Skills is a curated collection of Claude Skills — modular instruction packages that extend Claude's capabilities with specialized knowledge, workflows, and tool integrations. Skills are used across Claude.ai, Claude Code, and the Claude API.

## Repository Structure

```
awesome-claude-skills/
├── CLAUDE.md                   # This file
├── README.md                   # Main index of all skills with categories
├── CONTRIBUTING.md             # Contributor guide
├── template-skill/             # Minimal template for new skills
├── skill-creator/              # Meta-skill for creating other skills (includes scripts)
│   └── scripts/
│       ├── init_skill.py       # Scaffolds a new skill directory
│       ├── package_skill.py    # Validates and zips a skill for distribution
│       └── quick_validate.py   # Runs validation checks only
├── connect-apps-plugin/        # Installable Claude Code plugin (Composio integration)
├── document-skills/            # Office document skills (docx, pdf, pptx, xlsx)
├── composio-skills/            # 800+ auto-generated Composio app automation skills
└── <skill-name>/               # Individual curated skills (one directory per skill)
```

### Curated Skills (root level)

Each curated skill lives in its own directory:

```
skill-name/
├── SKILL.md            (required) — instructions + YAML frontmatter
├── LICENSE.txt         (optional) — skill-specific license
├── scripts/            (optional) — executable Python/Bash scripts
├── references/         (optional) — documentation loaded into context as needed
└── assets/             (optional) — fonts, templates, images used in output
```

### composio-skills/

Contains 800+ skills auto-generated for Composio toolkits. These are separate from the curated root-level skills and follow the same SKILL.md format. Do not edit these manually — they are generated from Composio's API.

### connect-apps-plugin/

A Claude Code plugin (not a skill) that enables real actions across 500+ apps via Composio. Install with:

```bash
claude --plugin-dir ./connect-apps-plugin
```

Then run `/connect-apps:setup` inside Claude Code.

## SKILL.md Format

Every skill requires a `SKILL.md` with YAML frontmatter followed by Markdown instructions:

```markdown
---
name: skill-name          # Required: lowercase, hyphenated
description: One-sentence description. Third-person voice ("This skill should be used when...").
---

# Skill Name

[Instructions in imperative/infinitive form]
```

### Frontmatter Rules

- `name`: lowercase, hyphen-separated, matches directory name
- `description`: single sentence; determines when Claude auto-triggers the skill; use third-person ("This skill should be used when..." not "Use this skill when...")
- Descriptions containing colons must be quoted in YAML

### Instruction Writing Style

- Write in **imperative/infinitive form** (verb-first): "To rotate a PDF, run `scripts/rotate_pdf.py`"
- Do NOT use second person ("you should", "your task is")
- No emojis
- Keep SKILL.md under ~5,000 words; move detailed reference material to `references/` files

## Creating a New Skill

Use the `skill-creator` scripts to scaffold and package skills:

```bash
# 1. Initialize a new skill directory
python skill-creator/scripts/init_skill.py <skill-name> --path ./

# 2. Edit the generated SKILL.md and add any scripts/references/assets

# 3. Validate and package for distribution
python skill-creator/scripts/package_skill.py <path/to/skill-folder>
```

The init script creates: `SKILL.md` template + example `scripts/`, `references/`, and `assets/` subdirectories.

The package script validates YAML frontmatter, naming conventions, and file structure before creating a distributable `.zip`.

## Skill Resource Types

| Directory | Purpose | Loaded into context? |
|-----------|---------|---------------------|
| `scripts/` | Deterministic executable code (Python/Bash) | Only if Claude reads them; can be executed directly |
| `references/` | Documentation, schemas, API specs Claude reads while working | On demand, as needed |
| `assets/` | Output resources (fonts, templates, images) Claude uses in produced artifacts | No |

**Progressive disclosure**: Metadata (~100 words) is always loaded; SKILL.md body (<5k words) loads when skill triggers; bundled resources load only as needed.

## README Conventions

When adding a skill to `README.md`:

1. Choose the correct category section (see below)
2. Add entry in **alphabetical order** within the category
3. Format exactly as: `- [Skill Name](./skill-name/) - One-sentence description. Inspired by [Source].`
4. No emojis, consistent punctuation, no trailing periods on the description before attribution

### README Categories

- **Document Processing** — Office/document format skills
- **Development & Code Tools** — Dev workflows, code quality, testing, tooling
- **Data & Analysis** — Data querying, research, analysis
- **Business & Marketing** — Leads, branding, competitive research, ads
- **Communication & Writing** — Writing, editing, meetings, social content
- **Creative & Media** — Images, video, design, visual artifacts
- **Productivity & Organization** — Files, tasks, personal productivity
- **Collaboration & Project Management** — Git, project tools, wikis
- **Security & Systems** — Forensics, threat hunting, security tooling
- **App Automation via Composio** — Pre-built Composio/Rube MCP workflow skills

## Contributing Workflow

```bash
# Fork the repo, then:
git checkout -b add-<skill-name>
# Add skill-name/SKILL.md (and optional resources)
# Update README.md in the appropriate category
git commit -m "Add [Skill Name] skill"
git push origin add-<skill-name>
# Open a PR titled "Add [Skill Name] skill"
```

PR description must include: problem solved, who uses this workflow, attribution/inspiration, and a usage example.

## Key Conventions

- **No duplicate skills** — search README before adding
- **Attribution** — include `**Inspired by:** [Person/Source]` when based on someone's workflow
- **Real use cases only** — skills must be based on actual usage, not hypotheticals
- **Tested** — verify the skill works before submitting
- **Safe** — skills must confirm before destructive operations
- **Portable** — work across Claude platforms when applicable
- **License** — repository is Apache 2.0; individual skills may include their own `LICENSE.txt`

## Development Branch

Active development happens on feature branches. The current working branch for AI-assisted changes is `claude/add-claude-documentation-hZY0w`. Always push to the designated branch, never to `master` directly.
