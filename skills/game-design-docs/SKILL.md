---
name: "game-design-docs"
description: "Build and sharpen a game's design docs. Use when discussing a game's mechanics, systems or terminology, or writing or editing a GDD, system page, game glossary or design decision."
---

# Game Design Docs

Actively build and sharpen the game's design as you discuss it: challenging features against the pillars, inventing play scenarios, and writing the **Game Design Doc** down the moment each piece crystallises. The GDD is the spec: every settled design answer has a home in it.

## File structure

If the project already has a GDD (any format or location), work in it and follow its layout. Otherwise:

```
docs/design/
├── GDD.md                 ← the north star
├── GLOSSARY.md            ← the game's own vocabulary
├── systems/
│   ├── combat.md
│   └── economy.md
└── decisions/
    └── 0001-permadeath.md
```

Create files lazily: only when you have something to write.

| What settled | Where it lands |
| --- | --- |
| Pitch, pillars, audience, platform, core loop, scope | `GDD.md` |
| How a system works: rules, states, edge cases, tuning knobs | `systems/<system>.md` |
| A term: the game's own word for a thing | `GLOSSARY.md` |
| A choice that's hard to reverse, surprising, and a real trade-off | `decisions/NNNN-slug.md` |
| A question the user deferred | **Open Questions** in the relevant file |

Write inline, as each answer settles. Never batch to the end.

## During the session

### Pillars first

Pillars (2-4 short statements of the experience the game must deliver) are the root of every design tree. If none exist, settle them before anything else. Then trace every feature to a pillar and call out any that serve none: "Crafting doesn't serve 'tense, short runs'. Cut it, or is there a pillar we haven't named?"

### Play concrete scenarios

Stress-test rules with specific moments: "Player has 1 HP, three enemies, and a heal on cooldown. What happens on death? What do they keep?" Invent scenarios that probe edge cases and the boundaries between systems.

### Hunt the degenerate strategy

For every system, ask what the optimal, cheesiest, or most boring way to play is, and whether the design tolerates it.

### Check the loops

Place every system in a loop: second-to-second, minute-to-minute, session, long-term. A system with no place in a loop is a smell. Ask what the player should *feel* at each scale, not just what happens.

### Failure and first-time states

Ask what losing looks like, and what the first five minutes teach and how.

### Scope pressure

Ask for the smallest version that still delivers the pillars, and what gets cut first.

### Sharpen fuzzy language

When the user says "level", ask: map, character level, or difficulty tier? Propose one canonical term and record it.

### Cross-reference

When the user states how something works, check the GDD, glossary and (if present) the game's code or data files. Surface contradictions: "The GDD says death resets currency, but you just said you keep half. Which is right?" When the user cites a reference game ("like Hades' boons"), look up how it works rather than asking.

### Numbers are knobs

Specific values (damage, costs, timers) are tuning, not decisions. Record them as `provisional` unless the user says a value is load-bearing.

## Formats

### GDD.md

```md
# {Game title}

**Pitch:** {one or two sentences}
**Audience / Platform:** {...}

## Pillars
1. **{Pillar}**: {one sentence on the experience it guarantees}

## Core Loop
{The loop at each relevant scale.}

## Systems
- [Combat](systems/combat.md): {one line}

## Scope
{Must-have vs. cut-first.}

## Open Questions
```

Keep it to a screen or two. Detail goes in system pages.

### systems/<system>.md

```md
# {System}

**Serves pillars:** {which}
**Purpose:** {what the player gets from it}

## Rules
{Precise enough to build from.}

## Edge Cases
{The scenarios you played through, and their answers.}

## Tuning Knobs
| Knob | Value | Status |
| --- | --- | --- |
| Dash cooldown | 1.5s | provisional |

## Open Questions
```

Omit empty sections.

### GLOSSARY.md

```md
# {Game title} Glossary

**Run**:
One attempt from the hub to death or victory.
_Avoid_: Round, session, life
```

Be opinionated: one word per concept, others under `_Avoid_`. One or two sentences per term, defining what it *is*. Bold other glossary terms inside definitions. Only the game's own terms; general game-dev jargon ("hitbox", "FPS") stays out unless the game uses it its own way. The glossary is vocabulary only: rules go in system pages.

### decisions/NNNN-slug.md

Offer a decision record only when all three hold:

1. **Hard to reverse**: changing it later costs meaningful rework or content.
2. **Surprising without context**: a future designer will wonder "why on earth did they do it this way?"
3. **A real trade-off**: there were genuine alternatives.

Good candidates: permadeath vs. persistence, monetization model, multiplayer or not, camera perspective, deliberate breaks from genre convention, outside constraints (platform, rating, team size), and non-obvious rejected alternatives.

```md
# {Short title}

{1-3 sentences: context, what we decided, and why.}
```

Add **Considered Options** or **Consequences** only when worth remembering. Number by scanning `decisions/` for the highest number and adding one. When a decision is superseded, write a new record, list the old approach in its Considered Options, and delete the old file.