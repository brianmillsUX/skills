# content-engine

Interface content no one mistakes for AI.

AI drafts give themselves away in the first line. content-engine is a Claude skill that removes the tells, so your buttons, errors, and empty states read like a designer wrote them. It also turns messy notes into updates a busy stakeholder can act on, and lets you rehearse the hard conversation first.

## See the difference

| Before | After |
|---|---|
| "Something went wrong." | "Couldn't save. The file is over 10 MB. Upload a smaller one." |
| "Submit" | "Save changes" |
| "We're the pricing team and have been working this quarter on a new way to price our services..." | "The new pricing page A/B test shows a 10% revenue increase. We want to launch publicly on Monday." |

## What it does

- **Writes UI content.** Every element gets a rule. Buttons name the action. Errors name the constraint and one next step. Empty states point to what to do next.
- **Sharpens updates.** Dump your notes and get three labeled parts a stakeholder can act on: Situation, Significance, and Call to Action.
- **Plays the skeptical stakeholder.** Rehearse with someone who interrupts, pushes back, and has another meeting in 10 minutes. Then get coached on whether you were Concise, Compelling, and Clear.
- **Preps you for the room.** Build a one-page file on each stakeholder. Before a meeting, get their likely first question, their likely objection, and an opening line.

## How it keeps content human

AI-written content has tells: stock marketing words, descriptions that repeat their headings, and the same sentence shape on every card. content-engine bans each one, then checks its own draft before you see it.

The writing follows Smart Brevity, Plainspoken Language, and AP Style, with the Oxford comma.

## Try it

- "Write the empty state for a saved reports page."
- "Review this error message: 'Something went wrong.'"
- "Turn these notes into an update for our VP of Product."
- "Roleplay my CFO. I need to ask for two more engineers."
- "Build a stakeholder file for Alex Rivera."

## What's inside

```
content-engine/
  SKILL.md                         Rules, routing, and self-check
  references/
    style-guide.md                 Words to avoid, plus the style rules
    brand-context.md               Default audience, voice, and constraints
    stakeholder-update.md          Notes to a three-part message
    stakeholder-roleplay.md        Rehearsal and feedback
    stakeholder-context.md         Stakeholder files and meeting prep
```

Claude loads only what the task needs. UI content pulls in the style guide and brand context. A stakeholder task pulls in one reference. Token use stays low.

## Install

**Claude:** zip the `content-engine` folder, then add it as a skill in your skills settings.

**Claude Code:** copy the folder to `~/.claude/skills/content-engine/` for every project, or to `.claude/skills/content-engine/` for one.

## Make it yours

The default `brand-context.md` describes a visual-asset product. Replace it with your audience, voice samples, anti-examples, and hard constraints before you use it for another brand. A brand context you supply in a request overrides the default.

## Pair it with Impeccable and UI/UX Pro Max

Each skill owns a lane:

| Skill | Owns |
|---|---|
| `ui-ux-pro-max` | Style, color palette, type, and design tokens |
| `impeccable` | Layout, motion, critique, accessibility audit, and polish |
| `content-engine` | Every string: headings, buttons, labels, empty states, errors, and onboarding text |

UI/UX Pro Max has no microcopy rules. Impeccable does touch strings: `clarify` rewrites unclear text, `onboard` and `harden` write empty states and error messages, and `delight` can add a playful tone. Let those commands find weak spots, then rewrite each string with content-engine.

Work in this order:

1. Generate the design system with `ui-ux-pro-max` (`--design-system --persist`).
2. Shape and build with `impeccable`.
3. Run content-engine over every string.
4. Finish with `impeccable` critique, audit, and polish. Keep the strings from step 3.

Add this to your project's `CLAUDE.md`:

```
Design and content skills:
- ui-ux-pro-max sets style, palette, and type. impeccable owns layout, motion, critique, audit, and polish.
- content-engine owns every user-facing string. Run it after layout is set and before impeccable polish.
- When an impeccable command (clarify, onboard, harden, delight, distill) changes a string, rewrite that string with content-engine. If their UX-writing guidance conflicts with content-engine, content-engine wins.
- Treat design-skill placeholder content as a draft. Rewrite it with content-engine.
- Brand voice for this project: [one-line audience and voice].
```
