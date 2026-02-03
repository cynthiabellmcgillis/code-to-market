---
description: Lesson 3 - Learn how to set up CLAUDE.md for better context
disable-model-invocation: true
---

# Lesson 3: Giving Claude Context

## What You'll Learn
- What CLAUDE.md is and why it matters
- How to create one for your projects
- The difference context makes in Claude's responses

---

## The Problem: Starting Fresh Every Time

Imagine having a new assistant every day who knows nothing about your company, your projects, or how you like things done. You'd spend half your time just explaining the basics.

Without context, that's what working with Claude is like. It's smart, but it doesn't know:
- What your project is about
- Your preferences and standards
- Important things to remember

## The Solution: CLAUDE.md

A `CLAUDE.md` file is like a **briefing document** for Claude. It lives in your project and gives Claude important context every time you start working.

Think of it as writing a note to a new team member: "Here's what you need to know about this project."

---

## What Goes in a CLAUDE.md?

### Project Overview
What is this project? Who is it for?

```markdown
# My Project

This is a marketing website for a B2B SaaS product targeting
small business owners.
```

### Preferences and Rules
How should Claude behave? What should it avoid?

```markdown
## Guidelines

- Use casual, friendly language (not corporate speak)
- Keep pages mobile-friendly
- Never remove existing analytics tracking
- When in doubt, ask before making changes
```

### Important Context
What does Claude need to know that isn't obvious from the code?

```markdown
## Important Notes

- The CEO reviews all homepage changes, so flag those
- We use Tailwind CSS for styling
- Images go in the /public/images folder
```

---

## Before and After: Why Context Matters

### Without CLAUDE.md

> **You:** "Add a new section to the homepage"
>
> **Claude:** *Adds a generic section with formal language and random styling*

### With CLAUDE.md (stating you want casual tone, Tailwind CSS)

> **You:** "Add a new section to the homepage"
>
> **Claude:** *Adds a section with casual language, using your existing Tailwind styles*

Same request, much better result.

---

## Where CLAUDE.md Files Live

You can have CLAUDE.md files in different places:

| Location | Scope |
|----------|-------|
| `~/.claude/CLAUDE.md` | Personal settings for all your projects |
| `your-project/CLAUDE.md` | Settings for that specific project |

Project-level files override personal ones for that project.

---

## Exercise: Create a CLAUDE.md

Let's create a simple CLAUDE.md for a hypothetical project. Ask Claude:

> "Create a CLAUDE.md file for a product marketing comparison page: Resend vs Sendgrid. We're positioning Resend as the modern, developer-friendly alternative. Tone should be confident but not aggressive. Always back claims with specifics. Put it in a new folder called 'resend-comparison-example'."

After Claude creates it, review the file:

> "Show me what you created"

Think about:
- Does it capture the key positioning?
- What else might help Claude write better marketing copy?
- How would this context shape the comparison page?

---

## Tips for Good CLAUDE.md Files

1. **Start simple** - You can always add more later
2. **Be specific** - "Friendly tone" is vague; "Use contractions, ask questions, avoid jargon" is specific
3. **Include non-obvious things** - Claude can read your code, so focus on things it can't infer
4. **Update as you learn** - Add things when Claude makes mistakes you want to prevent

---

## Key Takeaways

- CLAUDE.md gives Claude context about your project
- It's like a briefing document for a new team member
- Include: project overview, preferences, important context
- Good context = better results with less back-and-forth

---

## Next Lesson

Time to put everything together and learn common tasks.

Type `/lesson-04-workflows` to continue.

---

*Progress: Lesson 3 of 4 complete*
