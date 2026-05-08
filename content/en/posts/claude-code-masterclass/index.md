---
title: "Claude Code Masterclass: how I got started — and how you can too"
date: 2026-04-10
draft: false
tags: ["claude-code", "masterclass", "installation", "beginner"]
description: "Watched some free videos, made the all-in decision, spent two hours just trying things — and then it was clear: this is not a chatbot."
---

My colleagues thought I was learning to cook. No, I bought an online course about a terminal tool. Same level of confusion.

That was April 2026. I had watched a few free videos from Leo Everlast — calm explanations, no hype, no "AI is going to change everything". Just showing how the thing works. At some point I thought: all in or not at all. So I bought the course.

What happened next surprised me more than the course itself.

---

## Two hours that changed everything

I just started. No plan, no goal — opened Claude Code and spent two hours trying things out.

Somewhere in that time it became clear: this is not a chatbot. This is a tool.

In the browser you ask Claude something. In the terminal you give Claude a task — and it gets it done. It reads your files, writes code, runs commands. The difference between "Can you explain how to hammer a nail?" and someone who just picks up the hammer and does it.

---

## My first own project

After those two hours I noticed: my inputs are bad. Claude can only be as good as what I tell it.

So I set up a prompt coach — a small setup that automatically gives feedback after each of my inputs.

No tutorial. No course video. Just noticed a problem and solved it. That was my first self-solved problem. Not the last.

---

## What my surroundings say about it

Most of my colleagues and friends don't yet understand what's happening here. That's not meant as a criticism — the significance is hard to see from the outside.

Doesn't matter. I keep building.

---

## Which version do you need?

Claude Pro costs 20 euros a month — and that's it. No calculator, no surprise at the end of the month. You get Claude in the browser plus Claude Code with a generous usage limit.

Who this makes sense for: anyone who wants to try things out without breaking the bank. Anyone who wants to just get started without fighting through billing models first. And anyone who — like me — prefers a fixed amount in their head over open invoices.

My recommendation: start with Pro. If you eventually notice it's not enough anymore, you'll already know enough to take the next step.

---

## How to get started — Installation on Mac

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
# Output should look something like: v22.x.x
```

> **Pitfall:** Some Macs already have Node installed — but an old version. If the version number is below 18: `brew upgrade node`.

### Step 3 — Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

### Step 4 — Start

```bash
claude
```

On first start you'll be asked for your login details. Create a Claude Pro account at [claude.ai](https://claude.ai) — done. You're in.

---

## What now?

On this blog I show step by step what I'm building. Without coding skills. With guides you can follow along.
