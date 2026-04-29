# AI Solopreneur Knowledge Base Builder

A guided prompt sequence for solopreneurs to build a comprehensive, AI-ready business knowledge base.

## What This Is

A knowledge base is the strategic foundation that every AI tool you use can reference — your brand voice, your customer avatar, your positioning, your story, your design system, your decision frameworks. Once it exists, every piece of content, every email, every landing page, every business decision can be informed by documented context instead of starting from a blank page.

This repo contains **35 prompts** organized into **9 sections**. Run them in order, starting a fresh conversation for each prompt. By the end, you'll have **6 markdown files** that act as a business intelligence layer for every AI you work with.

## What You'll Build

| File | Purpose |
|------|---------|
| `00-avatar-profile.md` | Demographics, psychographics, emotional journey of your ideal customer |
| `01-brand-guide.md` | Positioning, differentiation, core identity |
| `02-competitive-analysis.md` | Competitor research and market gaps |
| `03-brand-voice-and-messaging.md` | Voice patterns, tone, messaging framework |
| `04-brand-design-system.md` | Colors, typography, spacing, components |
| `05-brand-story.md` | Transformation narrative, values, authenticity markers |
| `06-business-frameworks.md` | Operational and strategic decision frameworks |

## How to Use This Repo

1. Create a `knowledge-base/` folder somewhere in your projects.
2. Open the section you're working on, copy the `prompt.md` contents into a fresh AI conversation (Claude, ChatGPT, etc.).
3. Work through it conversationally — the prompts are designed to interview you, not just dump output.
4. When the section ends with a "Save to Knowledge Base" prompt, the AI will produce a completed markdown file. Save it into your `knowledge-base/` folder.
5. Move to the next section in a new conversation.

**Pacing:** Most people complete this over 1–2 weeks. Don't rush — the depth of your answers determines the quality of every future AI output.

## Sections

1. **[KB Structure Setup](01-kb-structure-setup/)** — Create the folder and starter files
2. **[Avatar & Customer Research](02-avatar-customer-research/)** — Define who you serve (8 prompts)
3. **[Competitive Analysis](03-competitive-analysis/)** — Position yourself in the market (6 prompts)
4. **[Brand Voice & Messaging](04-brand-voice-messaging/)** — Document how you sound (7 prompts)
5. **[Design System](05-design-system/)** — Define your visual identity (5 prompts)
6. **[Brand Story](06-brand-story/)** — Articulate your transformation narrative (4 prompts)
7. **[Business Frameworks](07-business-frameworks/)** — Document your decision patterns (3 prompts)
8. **[Integration & Testing](08-integration-testing/)** — Wire it all into CLAUDE.md (3 prompts)
9. **[Application Prompts](09-application-prompts/)** — Use the finished KB to produce real outputs (5 prompts)

## Pattern

Every section follows the same shape:

> **Discovery** (conversational Q&A) → **Documentation** (structured output) → **Save** (compile to KB file) → **Test** (verify AI can use it).

## Prerequisites

- An AI tool you can have a long conversation with (Claude, ChatGPT, etc.)
- A folder for your knowledge base
- Honesty — generic answers produce generic outputs

## Recommended AI

These prompts were written with Claude in mind and work especially well with Claude Code's `CLAUDE.md` auto-loading mechanism (Section 8 walks through that setup). They work with any capable LLM, but the integration step is Claude-specific.

## License

[CC BY 4.0](LICENSE) — you're free to use, adapt, and share these prompts for any purpose, including commercial, **as long as you give attribution**.

**Attribution:** Created by [AI Captains Academy](https://github.com/AI-Captains-Academy) / Jordan Urbs. From the AI Solopreneur course.

## Contributing

Found a prompt that could be sharper? Open an issue or PR. The goal is for solopreneurs to build the most useful business knowledge base possible — improvements welcome.
