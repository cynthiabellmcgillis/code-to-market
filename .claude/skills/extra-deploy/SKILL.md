---
description: Optional - Learn the basics of deploying projects with Vercel
disable-model-invocation: true
---

# Extra: Deploying Projects

## What You'll Learn
- What deployment means (in plain English)
- How to deploy with Vercel
- Managing environment variables (secrets)

---

## What is Deployment?

**Deployment** is taking your project from your computer and putting it on the internet where others can access it.

Think of it like this:
- Your computer = your private workshop
- Deployment = opening a store where customers can visit

### Common Deployment Platforms

| Platform | Best For |
|----------|----------|
| **Vercel** | Websites, web apps (very beginner-friendly) |
| **Netlify** | Similar to Vercel, also great for beginners |
| **Railway** | Apps that need databases |
| **Fly.io** | More complex apps |

We'll focus on **Vercel** because it's the most beginner-friendly.

---

## Deploying with Vercel

### Prerequisites

Before deploying, you need:
1. A Vercel account (free at vercel.com)
2. The Vercel CLI installed
3. Your project pushed to GitHub (optional but recommended)

### Check if Vercel is Set Up

Ask Claude:
> "Is the Vercel CLI installed on this computer?"

If not, you'll need to install it (Claude can help with this).

### The Deployment Process

Once Vercel is set up, deploying can be as simple as:

> "Deploy this project to Vercel"

Claude will:
1. Check if the project is configured for Vercel
2. Run the deploy command
3. Give you the URL where your site is live

---

## Environment Variables

Some projects need **secrets**—things like API keys, passwords, or configuration that shouldn't be in your code.

### What Are Environment Variables?

Environment variables are like secret notes that your app can read, but that aren't visible in your code.

| Example | Why It's Secret |
|---------|-----------------|
| Database password | Anyone with it could access your data |
| API key | Could cost you money if stolen |
| Secret tokens | Could let others impersonate your app |

### Setting Environment Variables in Vercel

**Option 1: Through Vercel Dashboard**
1. Go to your project on vercel.com
2. Settings → Environment Variables
3. Add your variables

**Option 2: Through Claude**
> "Add an environment variable to Vercel called API_KEY with value 'your-key-here'"

### Local vs Production Variables

You often have different values locally vs in production:

| Variable | Local | Production |
|----------|-------|------------|
| DATABASE_URL | Your test database | Real database |
| DEBUG | true | false |
| API_URL | localhost | real-api.com |

---

## Common Deployment Tasks

### First-time deploy:
> "Set up this project for Vercel and deploy it"

### Subsequent deploys:
> "Deploy the latest changes to Vercel"

### Check deployment status:
> "What's the status of my Vercel deployment?"

### See live URL:
> "What's the URL of my deployed site?"

---

## Exercise: Explore Deployment

Since deploying requires actual accounts and projects, this exercise is more exploratory.

**1. Check your setup:**
> "Check if I have the Vercel CLI installed and if I'm logged in"

**2. Learn about a project's deploy config:**

If you have a project you're working on:
> "Is this project configured for deployment? What platform?"

**3. Understand what would happen:**
> "If I wanted to deploy this tutorial as a website, what would be involved?"

---

## Troubleshooting Deployments

### "Build failed"
Ask Claude:
> "The Vercel deployment failed. Can you check the build logs and tell me what went wrong?"

### "Page not found" after deploy
Ask Claude:
> "My deployed site shows 404. Can you help figure out why?"

### Environment variable issues
Ask Claude:
> "The deployed site can't connect to the database. Can you check if the environment variables are set correctly?"

---

## Key Takeaways

- Deployment puts your project on the internet
- Vercel is beginner-friendly and often free
- Environment variables store secrets safely
- Claude can help with the entire deployment process

---

## Tutorial Complete!

You've finished all the lessons, including the optional extras. You now have a solid foundation for working with Claude Code.

### Quick Reference

| Task | Command/Approach |
|------|------------------|
| Start tutorial | `/start` |
| Get help | `/help` |
| Plan changes | Ask Claude to plan first |
| Save work | "Commit with message '...'" |
| Create skill | Add folder in `skills/` |
| Deploy | "Deploy to Vercel" |

### Keep Learning

- Practice on real projects
- Create skills for your repetitive tasks
- Set up CLAUDE.md files for your projects
- Don't be afraid to experiment!

---

*All lessons complete. Go build something!*
