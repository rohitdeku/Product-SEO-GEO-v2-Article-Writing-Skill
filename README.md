# Product SEO & GEO v2 Article Writing Skill

An agent skill (`saas-seo-geo-humanizer-v2`) for writing accurate, human-sounding tech and SaaS how-to tutorials optimized for **Google SEO**, **AI search citations (GEO)** in Gemini, ChatGPT, and AI Overviews, **contextual internal linking**, **Article JSON-LD schema**, and **anti-AI prose humanization**.

## What This Skill Does

- **Zero-Hallucination Guardrails:** Never invents UI button names, menu paths, pricing tiers, or file limits. Missing details are flagged with `[VERIFY: ...]` placeholders instead of guesses.
- **GEO & AI Citation Structure:** Opens the article and key question-format H2s with self-contained 40–60 word Answer Capsules that AI answer engines can quote cleanly without losing context.
- **Built-In Anti-AI Humanizer (Two-Pass Audit):** Strips structural AI tells rather than just swapping buzzwords—removing "not X but Y" contrasts, forced triads, em/en dashes, mechanical bold-label bullet lists, staged run-ups, and cliché vocabulary.
- **Complete SEO Deliverables:** Outputs URL slug, Meta Title (<60 chars), Meta Description (140–155 chars), numbered step-by-step workflows, troubleshooting/comparison tables, contextual internal link markers, screenshot slots with alt text, visible FAQs, valid `Article` JSON-LD, and a pre-publish checklist.

## Installation

Install using the `skills` CLI (requires Node.js 22.20+):

```bash
# Install into your current project
npx skills add rohitdeku/Product-SEO-GEO-v2-Article-Writing-Skill

# Install globally for all projects
npx skills add rohitdeku/Product-SEO-GEO-v2-Article-Writing-Skill -g

# Install for a specific coding agent (e.g., cursor, claude-code)
npx skills add rohitdeku/Product-SEO-GEO-v2-Article-Writing-Skill -a cursor

How to use
@saas-seo-geo-humanizer-v2 <slug-or-topic>
Target Language: <en / id / es>
Primary Tool URL: </tool-route>
Secondary Tool URLs: </tool-2>, </tool-3>
Mode: <Full Draft | Clean CMS>
