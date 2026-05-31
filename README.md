# ai-engineering-notes

Notes, reflections, and frameworks on AI-assisted software development — written from the perspective of a working senior engineer trying to make sense of the shift, not from the perspective of someone selling a course or a product.

The thesis these notes return to repeatedly:

> **AI-assisted development is harness engineering. The model is a commodity input. What you build is the scaffolding around it — the specs, skills, MCP servers, hooks, contracts, agents, and feedback loops that make working software fall reliably out the other end.**

## Articles

| File | Topic | Length |
|------|-------|--------|
| [`reflections/mastering-ai-assisted-development.md`](reflections/mastering-ai-assisted-development.md) | A reflective synthesis of Addy Osmani's *Mastering AI-Assisted Development* — the "harness engineering" frame, the substrate question, the playbook as compounding mechanism | ~9k words |

## Companion repo

A working implementation of the playbook discussed in the reflection lives at:

**[junyu-boston/claude-playbook](https://github.com/junyu-boston/claude-playbook)** — my personal Claude Code harness, source-controlled and symlinked into `~/.claude/` on every machine I work on.

That repo is what *Engineer B's compounding* (a concept introduced in the reflection) actually looks like in practice: every retro produces a commit, every machine pulls the same harness, and `git log` shows the harness improving over time.

## Also published

A condensed version of the harness-engineering article is published at:

- **[AI-Assisted Development Is Harness Engineering](https://junyu-boston.github.io/posts/ai-assisted-development-is-harness-engineering/)** — junyu-boston.github.io

The version in this repo is the longer working draft; the blog post is the polished cut.

## About the format

These are not blog posts in the conventional sense. They are working notes written for myself first — meant to be terse, opinionated, and dense with reasoning rather than smooth and SEO-friendly. They get published because:

1. Writing forces clarity I would not otherwise reach.
2. Other engineers thinking about the same problems may find the reasoning useful.
3. A public record of how my thinking evolves over time is itself a compounding asset.

Each article is dated implicitly via git history. If something here is wrong or contradicts a later note, the later note wins.

## Attribution

Where a note reflects on someone else's work (course, book, paper), the source is named at the top of the file. The course material in those cases belongs to its authors; the synthesis and framing in these notes are mine.
