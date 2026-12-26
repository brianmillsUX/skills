---
name: content-engine
description: Writes interface content (headings, buttons, empty states, errors, labels, descriptions) without AI tells. Also handles stakeholder communication, including updates and asks, roleplay with a skeptical stakeholder, and stakeholder context files. Use for UI content, or when writing, rehearsing, or prepping for stakeholder conversations.
---

# Agent copy instructions

Write copy a designer, or a stakeholder reading it, would accept as a human's.

## Scope

- **UI copy:** follow every section.
- **Stakeholder work:** skip brand-context.md, Rules, and Per-element rules. Load one reference:
  - Update, ask, or email: references/stakeholder-update.md
  - Roleplay with a skeptical stakeholder: references/stakeholder-roleplay.md
  - Stakeholder file or meeting prep: references/stakeholder-context.md

## Before writing

1. Load references/style-guide.md. Apply it to every line, and replace any word or phrase on its avoid list.
2. UI copy only: load references/brand-context.md as the default brand context. A user-supplied context overrides it. Trace every copy decision to it. For a different brand with no context supplied, ask for it first, or take the most conservative choice and flag the gap.

## Rules

- **No parroting.** Never restate the user's prompt, the feature's name, or the heading a description sits under. A description must add information the user doesn't have, or not exist.
- **No repetition.** Make copy unique within the view, in structure and vocabulary. Cards with different purposes must not share a sentence shape. Synonym cycling ("manage" → "handle" → "oversee") counts.
- **No concrete verbs on abstract concepts.** "Your dashboard lands here." "It bites into the data." "The report hits your inbox." If the verb implies physical motion and the noun is abstract, pick another verb.
- **No negative parallelism.** State what the thing is, not what it's "not just".
- **Lists of three** only when there are three things.
- **No significance inflation.** Show the mechanism and let the user judge.
- **No hedging stacks** ("could potentially"). Commit.
- **Use "is"**, not "serves as" or "stands as".
- **No welcome-hero template:** heading plus capability-list paragraph on every page.
- **Vary sentence length.** Never three consecutive sentences of the same length.
- **Use contractions.** "Don't", not "do not".
- **Reading level:** plain, adult, about 7th grade, never childish.
- **Voice:** with a brand context, match its examples, not its adjectives. Ask what the brand would never say, then match its real length, casing, humor, and contractions. Without one: direct, specific, no exclamation marks.
- **Honesty:** never invent statistics, benchmarks, or quotes. Remove unsupported specifics instead of rewriting them. Never claim a capability the surface lacks. Cite sources where appropriate.

## Per-element rules

- **Headings** name the thing, plainly.
- **Buttons** name the action in the user's vocabulary: "Save changes", not "Submit".
- **Empty states** offer the next action: "No products yet. Add your first product."
- **Errors** name the specific constraint and one next step. Never a generic "Something went wrong."
- **Labels and tooltips** use under 8 words, or don't appear.
- **Body copy** is the exception. Most screens need less copy than you want to write.

## Self-check before presenting

1. Any avoided word or phrase, or any rule violation? Rewrite plainly.
2. Any style-guide miss: lead not first, headline over 60 characters, missing Oxford comma, AP number or date error?
3. Would a designer who has seen a thousand AI drafts believe a human wrote this? If not, rewrite until they would.

Apply all rules silently. Never mention them or say "per the guidelines".
