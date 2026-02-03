---
description: Lesson 4 - Learn common tasks like editing files and using git
disable-model-invocation: true
---

# Lesson 4: Common Tasks

## What You'll Learn
- How Claude reads and edits files
- Git basics: saving your work with commits
- A real hands-on exercise putting it all together

---

## Working with Files

Claude can read any file in your project and make changes to it. Here's how to work with files effectively.

### Reading Files

You can ask Claude to look at files in several ways:

> "Show me the homepage file"

> "What's in the CLAUDE.md?"

> "Read the config and explain what each setting does"

### Editing Files

When you want changes, be specific:

> "In the homepage, change the headline from 'Welcome' to 'Get Started Today'"

> "Add a new paragraph after the introduction section"

> "Remove the old testimonial and replace it with this new one: [your text]"

### Creating Files

Claude can create new files too:

> "Create a new page called 'about.md' with a brief company description"

---

## Git Basics: Saving Your Work

Git is like "save points" in a video game. It tracks changes so you can:
- See what changed and when
- Go back if something breaks
- Collaborate with others

### Git vs GitHub: What's the Difference?

This confuses a lot of people, so let's clear it up:

**Git** = A tool that runs on your computer. It tracks changes to files in a folder. Everything happens locally—on your machine, in your project folder.

**GitHub** = A website where you can upload your git history. Think of it as cloud storage for your project's save points.

Here's how they work together:

```
Your Computer                          The Internet
┌─────────────────┐                   ┌─────────────────┐
│                 │                   │                 │
│  Your Project   │     "push"        │     GitHub      │
│  Folder + Git   │  ──────────────►  │   (backup &     │
│                 │                   │   sharing)      │
│  (local saves)  │  ◄──────────────  │                 │
│                 │     "pull"        │                 │
└─────────────────┘                   └─────────────────┘
```

**The key insight:** When you "commit" with git, you're saving locally. The changes only go to GitHub when you "push" them. You can make many commits on your computer before ever pushing to GitHub—or never push at all.

**Why this matters:**
- Commits are instant and private—they're just on your machine
- Pushing to GitHub backs up your work and lets others see it
- You can work offline; git doesn't need the internet
- GitHub is where deployment tools and collaborators get your code

### The Key Concepts

| Term | What It Means |
|------|---------------|
| **Commit** | A saved snapshot of your changes (local) |
| **Push** | Upload your commits to GitHub |
| **Pull** | Download changes from GitHub to your computer |
| **Status** | See what files have changed |
| **Diff** | See exactly what changed in each file |

### Common Git Tasks with Claude

**See what's changed:**
> "What files have I modified?"

> "Show me the git status"

**Save your work locally (commit):**
> "Commit these changes with the message 'Updated homepage headline'"

**Upload to GitHub (push):**
> "Push my changes to GitHub"

**Download latest from GitHub (pull):**
> "Pull the latest changes"

**See recent history:**
> "Show me the last 5 commits"

---

## The Commit Workflow

Here's a typical workflow when making changes:

1. **Make changes** - Edit files with Claude's help
2. **Review** - "Show me what changed"
3. **Commit** - "Commit with message 'description of what you did'"

### Good Commit Messages

Write messages that describe *what* you did:

| Not Great | Better |
|-----------|--------|
| "Updates" | "Add contact form to footer" |
| "Fixed stuff" | "Fix broken link on about page" |
| "Changes" | "Update pricing from $10 to $15" |

---

## Exercise: Make a Change and Commit

Let's practice the full workflow. We'll make a small change to this tutorial and save it.

**Step 1: Make a change**

Ask Claude:
> "Add a new tip to the bottom of the start skill file. The tip should say: 'Remember, there are no wrong answers—experimenting is how you learn!'"

**Step 2: Review the change**

Ask Claude:
> "Show me what changed in that file"

**Step 3: Commit it**

Ask Claude:
> "Commit this change with the message 'Add encouraging tip to start lesson'"

**Step 4: Verify**

Ask Claude:
> "Show me the latest commit"

Congratulations! You just completed the developer workflow of edit → review → commit.

---

## Quick Reference

### File Tasks
- "Show me [filename]" - Read a file
- "Change X to Y in [filename]" - Edit a file
- "Create [filename] with [content]" - New file

### Git Tasks
- "What changed?" / "Git status" - See modifications
- "Commit with message '[description]'" - Save changes locally
- "Push to GitHub" - Upload commits to GitHub
- "Pull latest changes" - Download from GitHub
- "Show recent commits" - See history

---

## Key Takeaways

- Claude can read, edit, and create files for you
- Git (local) tracks changes; GitHub (cloud) stores and shares them
- Commits save locally; push uploads to GitHub
- The workflow: make changes → review → commit → push
- Good commit messages describe what you did

---

## Congratulations!

You've completed the core Claude Code tutorial! You now know how to:

- Understand what Claude Code is and how it works
- Write effective prompts and use planning mode
- Set up context with CLAUDE.md
- Edit files and save your work with git

## What's Next?

**Optional extras** to continue learning:
- `/extra-skills` - Create your own custom skills
- `/extra-deploy` - Deploy projects to the web

**Or start using Claude Code** on your real projects! Remember:
- Start with small tasks to build confidence
- Use planning mode when you're unsure
- Add a CLAUDE.md to your projects
- Don't be afraid to experiment

---

*You did it! Tutorial complete.*
