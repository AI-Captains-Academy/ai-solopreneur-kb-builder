# 8.1 Setup CLAUDE.md Configuration

I need help creating a CLAUDE.md configuration file that automatically loads my knowledge base files in every conversation.

**My Current Setup:**

I have a knowledge-base folder in my project root with these files:
- 00-avatar-profile.md
- 01-brand-guide.md
- 02-competitive-analysis.md
- 03-brand-voice-and-messaging.md
- 04-brand-design-system.md
- 05-brand-story.md
- 06-business-frameworks.md

**What I Need:**

Create a CLAUDE.md file for my workspace root that:

1. Uses @path imports, like `@knowledge-base/01-brand-guide.md`, to load all 7 KB files automatically
2. Includes clear instructions telling you (AI) how to USE this knowledge:
   - When writing content, match my documented brand voice
   - When designing anything, follow my design system
   - When making recommendations, align with my business frameworks
   - When creating messaging, speak to my documented avatar
   - When telling my story, reference my documented narrative

3. Organizes imports into logical sections (Brand Identity, Communication, Strategy)

4. Adds a header explaining what this file does (so I remember when I look at it later)

**Format the CLAUDE.md file as clean markdown with:**
- Clear section headers
- Comments explaining each section
- All @path imports, like `@knowledge-base/01-brand-guide.md`, using relative paths from workspace root
- Specific instructions that ensure you apply KB knowledge, not just acknowledge it

Show me the complete file I should create.
