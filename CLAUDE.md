# Code to Market

This project contains a Claude Code tutorial designed for non-technical users (marketers, PMs, designers).

## Claude Code Tutorial

### Structure
```
.claude/
└── skills/
    ├── start/SKILL.md              # Welcome & curriculum
    ├── lesson-01-intro/SKILL.md    # What is Claude Code?
    ├── lesson-02-prompting/SKILL.md # Prompts & planning mode
    ├── lesson-03-claude-md/SKILL.md # Setting up context
    ├── lesson-04-workflows/SKILL.md # File editing & git
    ├── extra-skills/SKILL.md       # Optional: Custom skills
    └── extra-deploy/SKILL.md       # Optional: Vercel deploy
```

### Lessons

**Core Path (Required):**
1. `/start` - Welcome, curriculum overview
2. `/lesson-01-intro` - What is Claude Code, basic commands
3. `/lesson-02-prompting` - Writing prompts, planning mode
4. `/lesson-03-claude-md` - CLAUDE.md context files
5. `/lesson-04-workflows` - File editing, git commits

**Optional Extras:**
- `/extra-skills` - Creating custom skills
- `/extra-deploy` - Deploying with Vercel

### Usage

Start the tutorial by typing:
```
/start
```

### Design Principles
- Non-technical language throughout
- Hands-on exercises in every lesson
- Progressive skill building
- `disable-model-invocation: true` on all skills (user controls execution)
