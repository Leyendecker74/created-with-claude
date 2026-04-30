---
title: "Claude Code Masterclass — How It All Started"
date: 2026-04-10
draft: false
tags: ["claude-code", "masterclass", "installation", "beginner"]
description: "I bought the Claude Code Masterclass by Everlast, went through it multiple times — and here's what I learned. Plus: How to install Claude Code on Mac and PC."
cover:
  image: ""
  alt: ""
---

On April 10, 2026, I bought the **Claude Code Masterclass by Everlast**. That was the starting point for this blog.

## Why I Got the Masterclass

I'm a photographer — not a developer. I had been using Claude in the browser for a while, but I kept feeling like there was more to it. A friend mentioned that Claude Code runs directly in the terminal and is much more powerful there. That got me curious.

The Everlast masterclass was exactly what I needed: no jargon, clear structure, real examples.

## What I Took Away from the Masterclass

I didn't go through it once — I went through it **multiple times**. The first time, I only half understood things. The second time, it clicked. By the third time, I started working on my own projects.

The key takeaways:

- Claude Code is not a chat — it's a **tool in the terminal**
- You don't need to know how to code — you just need to describe things clearly
- Context is everything: the more I explain to Claude about my project, the better the result
- Small steps beat big leaps: one clear step at a time

## What Happened Next

This blog is the result. I document everything I build with Claude Code here — with full instructions so you can replicate it yourself.

No programming skills required. I promise.

---

## Guide: Install Claude Code on Mac

### Step 1: Install Homebrew

Homebrew is a utility that simplifies installing other programs. Open Terminal (Applications → Utilities → Terminal) and paste this command:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Press Enter and follow the instructions. This takes a few minutes.

### Step 2: Install Node.js

Claude Code runs on Node.js. With Homebrew, installation is simple:

```bash
brew install node
```

Check if it worked:

```bash
node --version
```

You should see a version number, e.g. `v22.0.0`.

### Step 3: Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

### Step 4: Start Claude Code

```bash
claude
```

On first launch, you'll be asked for your **Anthropic API key**. Get it at [console.anthropic.com](https://console.anthropic.com) — you'll need to create an account and generate a key.

Done. You're in.

---

## Guide: Install Claude Code on PC (Windows)

### Step 1: Install Node.js

Go to [nodejs.org](https://nodejs.org) and download the **LTS version** (the left green button). Run the installer and click through — leave everything on default.

Check if it worked: Open the **Command Prompt** (Windows key → type "cmd" → Enter) and type:

```
node --version
```

You should see a version number.

### Step 2: Install Claude Code

In the Command Prompt:

```
npm install -g @anthropic-ai/claude-code
```

### Step 3: Start Claude Code

```
claude
```

On first launch, you'll be asked for your **Anthropic API key**. Get it at [console.anthropic.com](https://console.anthropic.com).

---

## Frequently Asked Questions

**Does Claude Code cost anything?**
The installation is free. But you need an Anthropic API key — it's billed by usage. For getting started, a few dollars per month is enough.

**Do I need to know how to code?**
No. You describe what you want in plain language — Claude Code does the rest.

**What can I build with it?**
That's exactly what I show on this blog. Just check out the other posts.
