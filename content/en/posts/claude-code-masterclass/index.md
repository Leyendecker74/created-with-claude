---
title: "From Carpenter to Terminal User — How I Got Started with Claude Code"
date: 2026-04-10
draft: false
tags: ["claude-code", "masterclass", "installation", "beginner"]
description: "I bought the Claude Code Masterclass by Everlast, went through it three times — here's what I got out of it. Plus: how to install Claude Code on Mac and PC."
---

I'm 52 years old, a trained carpenter, and I've been regularly sitting at my Mac's terminal for a few months now. How did that happen?

Short version: Claude Code. Long version: keep reading.

---

## The Moment Before Buying

I had been using Claude in the browser for a while. Chat here, question there. Useful — but somehow limited. Then I started watching videos by Everlast. Well explained, clear structure. I watched several of them and noticed: there's more here.

The turning point came when I understood that Claude Code runs directly in the terminal — and there it's a completely different tool than the browser chat.

> **The difference:** In the browser you ask questions. In the terminal you assign tasks. Claude Code reads your files, writes code, executes commands — directly in your project. This isn't chat anymore. This is a tool.

For that step I didn't want trial-and-error. I wanted a solid foundation. So I bought the **Claude Code Masterclass by Everlast**.

---

## What the Masterclass Delivered

I didn't go through it once. I went through it **three times**.

First pass: I took notes and didn't understand a lot. Second pass: things started clicking. Third pass: I stopped taking notes — and started building my own projects.

**What I actually learned:**

| Topic | What it means |
|---|---|
| Context management | The more you explain to Claude about your project, the better the result |
| Terminal prompting | Tasks instead of questions — Claude Code thinks in steps, not answers |
| Project structure | How to organize files so Claude Code works efficiently |
| CLAUDE.md | The "user manual" for your project — Claude reads it on every start |

Sounds technical. But it isn't really. It's more like explaining to a very capable colleague how your operation works.

---

## Why It Works Even Without Coding Skills

I can't code. I've never coded. I understand what variables and loops are — but I don't write code.

Yet I build working tools with Claude Code. This blog for example. Automations. Scripts that take work off my plate.

My background in the trades helped — not programming knowledge. As a carpenter you learn: first understand what needs to be built, then choose the right tool, then execute cleanly. Claude Code works the same way.

> **Pro tip:** Tell Claude Code what you want to achieve — not how. "Create a CSV file with all images from this folder" works. "Write a Python function that uses os.listdir and..." makes it unnecessarily complicated.

---

## Guide: Install Claude Code on Mac

### Step 1 — Install Homebrew

Homebrew is a package manager for Mac. Simply put: it makes installing other programs possible with one command. Open Terminal (Applications → Utilities → Terminal) and paste:

```bash
# Install Homebrew — run once, then leave it alone
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Takes a few minutes. Just let it run.

### Step 2 — Install Node.js

Claude Code needs Node.js as its foundation. With Homebrew it's one line:

```bash
brew install node

# Check if it worked
node --version
# Should look like: v22.x.x
```

> **Watch out:** Some Macs already have Node.js installed — but an old version. If `node --version` shows a number below 18, just run `brew upgrade node`.

### Step 3 — Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

### Step 4 — Start

```bash
claude
```

On first launch, Claude Code asks for an **Anthropic API key**. Get it at [console.anthropic.com](https://console.anthropic.com) — create an account, generate a key, paste it in. Done.

> **What does it cost?** Installation is free. The API key is billed by usage. For getting started and normal use, expect €5–15 per month — depending on how intensively you work.

---

## Guide: Install Claude Code on PC (Windows)

### Step 1 — Install Node.js

Go to [nodejs.org](https://nodejs.org) and download the **LTS version** (the left button). Run the installer, leave everything on default, click through.

Check if it worked: press the Windows key, type `cmd`, hit Enter. In the black window:

```
node --version
```

You see a version number? Good. Continue.

### Step 2 — Install Claude Code

In the same black window (Command Prompt):

```
npm install -g @anthropic-ai/claude-code
```

> **Windows gotcha:** If you get an error about "execution policies", open Command Prompt as Administrator (right-click → Run as administrator) and first run: `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`

### Step 3 — Start

```
claude
```

Enter your API key — done. You're in.

---

## What Now?

This blog shows step by step what I build with Claude Code. Without programming skills. With guides to replicate everything.

You don't need a course — but I recommend it anyway. Not because it's required, but because it makes getting started in the terminal a lot smoother.
