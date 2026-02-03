---
description: Optional - Learn how to create your own custom skills
disable-model-invocation: true
---

# Extra: Creating Your Own Skills

## What You'll Learn
- What skills are and why they're useful
- The basic structure of a skill
- How to create your own personal skills

---

## What Are Skills?

Skills are **reusable prompts** that you can trigger with a simple command. Instead of typing the same instructions over and over, you create a skill once and use it forever.

### Examples of Useful Skills

| Skill | What It Does |
|-------|-------------|
| `/morning-standup` | Summarizes what changed since yesterday |
| `/write-social` | Drafts social media posts for recent updates |
| `/weekly-report` | Generates a summary of the week's work |
| `/check-content` | Reviews content for brand voice and typos |

---

## Skill Structure

A skill lives in a folder with a `SKILL.md` file:

```
your-project/
└── skills/
    └── my-skill/
        └── SKILL.md
```

### The SKILL.md File

```markdown
---
description: Brief description shown in skill list
disable-model-invocation: true
---

# Skill Title

Instructions for Claude go here.

Claude will follow these instructions when someone runs the skill.
```

### The Frontmatter

The part between `---` markers is called frontmatter:

| Field | Purpose |
|-------|---------|
| `description` | Short description (shows in `/help`) |
| `disable-model-invocation` | If true, Claude doesn't auto-run after showing the skill |

---

## Example: A Social Media Skill

Let's look at a practical example—a skill that helps write social posts:

```markdown
---
description: Draft social media posts about recent changes
disable-model-invocation: true
---

# Social Media Drafts

Look at recent commits and changes, then draft social media posts.

## Guidelines
- Keep posts under 280 characters for Twitter/X
- Use casual, friendly tone
- Include relevant hashtags
- Create versions for: Twitter, LinkedIn, casual announcement

## Output Format
Give me 3 options for each platform so I can choose.
```

Now whenever you type `/write-social`, Claude knows exactly what to do.

---

## Creating Personal Skills

You can create skills that work across all your projects by putting them in your home directory:

```
~/.claude/
└── skills/
    └── my-personal-skill/
        └── SKILL.md
```

These skills are available everywhere, not just in one project.

---

## Exercise: Create Your First Skill

Let's create a simple skill together. Ask Claude:

> "Create a skill called 'quick-summary' in this tutorial's skills folder. It should ask Claude to summarize the current project in 3 bullet points: what it is, who it's for, and what the main files are."

After it's created, test it:

> "Run /quick-summary"

Did it work? If not, ask Claude to help troubleshoot.

---

## Skill Ideas for Non-Developers

Here are skills that might be useful for your work:

### For Marketing
- `/draft-email` - Draft marketing emails based on a topic
- `/blog-outline` - Create outlines for blog posts
- `/competitor-check` - Analyze competitor pages

### For Project Management
- `/daily-update` - Summarize today's changes
- `/find-todos` - Search for TODO comments and list them
- `/meeting-notes` - Format rough notes into clean summaries

### For Content Work
- `/check-tone` - Review content for consistent voice
- `/simplify` - Make content more readable
- `/translate-context` - Add context for translation

---

## Tips for Good Skills

1. **Be specific** - Vague skills give vague results
2. **Include examples** - Show Claude what good output looks like
3. **Set constraints** - Length limits, format requirements, etc.
4. **Test and iterate** - Refine based on real usage

---

## Key Takeaways

- Skills are reusable prompts triggered by `/skill-name`
- They live in `skills/skill-name/SKILL.md`
- Personal skills go in `~/.claude/skills/`
- Good skills save time on repetitive tasks

---

## Next Extra Lesson

Learn how to deploy projects to the web.

Type `/extra-deploy` to continue.

---

*Optional lesson complete*
