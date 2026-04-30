---
title: "Claude Code Masterclass: what I got out of it — and how to start"
date: 2026-04-10
draft: false
tags: ["claude-code", "masterclass", "installation", "beginner"]
description: "I went through the Everlast Masterclass three times. Here's what stuck — plus a step-by-step install guide for Mac and PC."
---

On April 10, 2026 I bought the Claude Code Masterclass from Everlast. Three full passes later, I'm building my own projects. This blog, for example.

If you're wondering whether the course is worth it — and how to get started yourself — keep reading.

---

## How I ended up here

I'd been using Claude in the browser for a while. Useful, but somehow narrow. Then I came across Everlast's free videos.

I watched several of them before I even thought about paying. Calm explanations, no hype.

The turning point: Claude Code runs in the terminal — and there it's a different tool than the browser chat.

> **The difference:** In the browser you ask questions. In the terminal you give tasks. Claude Code reads your files, writes code, runs commands — right inside your project. That's not chat anymore. That's a tool.

I didn't want to guess my way through that step. So: course bought.

---

## What the Masterclass gave me

I went through it three times. Not out of diligence — because each pass left something different behind.

- **First pass:** Took a lot of notes, understood little.
- **Second pass:** Things started to click.
- **Third pass:** Notebook closed, own projects open.

**What stuck:**

| Topic | What it means |
|---|---|
| Context management | The better you explain your project, the better the result |
| Prompting in the terminal | Tasks instead of questions — Claude thinks in steps |
| Project structure | Lay out folders and files so Claude can work efficiently |
| CLAUDE.md | The manual for your project — Claude reads it on every start |

Sounds technical. It isn't. It's more like explaining to a capable employee how your business runs.

---

## Why this works without coding

I can't program. I know what variables and loops are — but I don't write code.

Still, what I build runs. Because I describe what I want to achieve, and Claude takes care of the rest.

Carpentry helps more than coding knowledge here: first understand, then pick the tool, then execute cleanly.

> **Pro tip:** Tell Claude what you want to achieve — not how. "Create a CSV with all images from this folder" works. "Write a Python function using os.listdir and..." makes it unnecessarily complicated.

---

## Guide: install Claude Code on Mac

### Step 1 — Install Homebrew

Homebrew is like an app store for the terminal. Open **Applications → Utilities → Terminal** and paste:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Takes a few minutes. Let it run.

### Step 2 — Install Node.js

Claude Code needs Node.js as its base.

```bash
brew install node
node --version
# Output should look like: v22.x.x
```

> **Pitfall:** Some Macs already have Node installed — but an old version. If the version is below 18: `brew upgrade node`.

### Step 3 — Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

### Step 4 — Start

```bash
claude
```

On first start Claude Code asks for an **Anthropic API key**. Get one at [console.anthropic.com](https://console.anthropic.com) — create an account, generate a key, paste it. Done.

> **What does it cost?** Installation is free. The API key is billed by usage. My monthly cost runs between 5 and 15 euros, depending on how much I work with it. Your numbers may differ.

---

## Guide: install Claude Code on PC (Windows)

### Step 1 — Install Node.js

Go to [nodejs.org](https://nodejs.org) and download the **LTS version** (left button). Run the installer, keep all defaults, click through.

Check it: press the Windows key, type `cmd`, hit Enter. In the black window:

```
node --version
```

See a version number? Move on.

### Step 2 — Install Claude Code

In the same window:

```
npm install -g @anthropic-ai/claude-code
```

> **Windows pitfall:** If you get an "execution policy" error, open PowerShell as Administrator (right-click → Run as administrator) and run once: `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`

### Step 3 — Start

```
claude
```

Paste your API key — done. You're in.

---

## What now?

This blog shows step by step what I'm building. Without coding skills. With copy-along guides.

You don't strictly need the Masterclass. But it makes the entry into the terminal a lot more pleasant — especially if you come from a world where a terminal had no business being open.
