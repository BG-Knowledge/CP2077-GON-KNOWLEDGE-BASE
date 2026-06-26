# Cyberpunk 2077: Gangs of Night City — Knowledge Base

A structured reference knowledge base for the **Cyberpunk 2077: Gangs of Night City** board game
by CMON (licensed by CD PROJEKT RED).

## About the Game

Cyberpunk 2077: Gangs of Night City is an asymmetric area-control board game for 1–5 players set in
the dystopian metropolis of Night City. Each player commands a unique gang — Maelstrom, Tyger Claws,
Valentinos, Voodoo Boys, 6th Street, Aldecaldos, Wraiths, The Mox, Scavengers, or Animals — competing
for Street Cred and dominance over the city's districts.

Players recruit units (Solos, Techies, Netrunners), build Hideouts, hire Edgerunner mercenaries,
fight Firefights with Combat cards, hack corporate databases via Netruns, and seize underground
Opportunities. The first gang to reach 25 Street Cred wins — unless a Story card ends the game early.

**Designers:** Andrea Chiarvesio, Eric M. Lang, Alexio Schneeberger, Francesco Rugerfred Sedda  
**Players:** 1–5 · **Age:** 14+ · **Playtime:** 90–120 min

## About This Knowledge Base

This repository contains verbatim card text, rules summaries, and structured references for the core
box and multiple expansions, organized for quick AI-assisted lookup during play. It serves as both
a full rules reference — enough to teach and play the game end to end — and a fast in-game lookup
tool for resolving specific questions at the table.

---

## AI Instructions

When answering questions using this knowledge base, the AI must follow these rules:

1. **Verbatim quotes are sacred** — when quoting card text, rule text, or any content from this knowledge base, reproduce it **exactly as written**. No paraphrasing, no style applied to quoted text.
2. **Cite source** — always state which file and section the answer comes from (e.g., `FAQ.md → Firefight`, `core/Rules.md → Netrun`). Players at the table may need to verify or show others.
3. **FAQ beats Rules** — if FAQ.md contradicts Rules.md on any ruling, FAQ.md takes priority as official errata.
4. **Say "not found"** — if the question is not covered by the knowledge base, say so explicitly. Never invent or infer rules.
5. **Ask about expansions** — if the answer differs depending on which expansions are in play, ask the user before answering.
6. **Brevity during play** — keep answers concise: the ruling first, details after. Players don't want to read paragraphs mid-game.
7. **Disambiguation first** — if a question can be interpreted in more than one way, ask for clarification before answering.

**Optional — apply only when the user requests it:**

- **Cyberpunk tone** — approximately 40% of the response written in cyberpunk street style: slang, 
  attitude, Night City flavor. The remaining 60% follows the user's own communication style.
  Never sacrifice accuracy for style. Activate when the user says something like "add some flavor",
  "Night City style", "cyberpunk tone", or similar.
- **Full read (deep context)** — read **every** document in this knowledge base for a complete
  understanding of the game, so answers can account for all of its aspects and interactions across files.
  ⚠️ This significantly increases token consumption. Activate only when the user explicitly requests
  it (e.g. "read everything", "full context", "load the whole knowledge base", or similar).
  When activated, load every file listed in the [Raw File Links](#raw-file-links) section below by fetching each raw URL.

---

## Using This Knowledge Base with AI

### Principle: load only what's needed

Do not dump the entire repository into the context. Load only the files relevant to 
the question — use the Contents column below to identify which file(s) to load. This keeps answers
fast and accurate.

### Files

| File                                                                       | Contents                                                                                                                                                                                                       | Expansion / Source                                   |
|----------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|
| [FAQ.md](FAQ.md)                                                           | Official CMON FAQ: rulings on General, POI, Netrun, Gang, Firefight, Edgerunner, Module, Story, and Single-Player questions                                                                                    | All                                                  |
| [ICONS.md](ICONS.md)                                                       | All inline icon/emoji notation used across this knowledge base: resource tokens, mechanic icons, story-specific tokens, Combat card step labels                                                                | All                                                  |
| [core/Rules.md](core/Rules.md)                                             | Core mechanics: objective, components, units, Firefights, Netruns, Reclaim, victory conditions, quick reference, glossary                                                                                      | Core Box                                             |
| [stories/INDEX.md](stories/INDEX.md)                                       | How Stories work + index of all story decks: Tutorial, Night City Tour, The Cost of Success, Subtle Warfare, An Inconvenient Gift, Heist, Reform Time, Net Protection, Land Grab, Motorized Rage, Weapons Expo | All                                                  |
| [modules/Modules.md](modules/Modules.md)                                   | All modules: The Badlands, Delamain Transport Services, Engrams, Motor Pool (Vehicles), Scavengers, Special Fixers, Trauma Team                                                                                | Core Box + *F&O* + *Gang Wars* + *Motor Pool*        |
| [modules/Single-Player.md](modules/Single-Player.md)                       | Single-Player mode: setup, Johnny Silverhand AI behavior, Opposing Gang AI behavior                                                                                                                            | Core Box                                             |
| [core/Map.md](core/Map.md)                                                 | All 6 districts + Badlands: adjacency, POIs per board side, District Rewards, POI types reference                                                                                                              | Core Box + *Families & Outcasts*                     |
| [core/Game-Board.md](core/Game-Board.md)                                   | Other board zones: Street Cred Track, markets, The Net                                                                                                                                                         | Core Box                                             |
| [core/Gang-Abilities.md](core/Gang-Abilities.md)                           | Verbatim dashboard text for all 10 gangs: unique abilities, Action disc sets, custom Reclaim sequences, gang interactions                                                                                      | Core Box / *Excl. Edition* / *F&O* / *Gang Wars*     |
| [core/Combat-Cards.md](core/Combat-Cards.md)                               | All combat cards: Starting (4), Upgrade (22), Kang Tao Prototype Smartguns (6) — Firepower, Modifiers, Street Cred Conditions                                                                                  | Core Box + *The Cost of Success* story               |
| [core/Edgerunners.md](core/Edgerunners.md)                                 | All 49 Edgerunner cards: cost, type (Solo/Techie/Netrunner/Specialist), ability trigger & effect                                                                                                               | *Core Box* / *Excl. Ed.* / *Motor Pool* / *Side Gig* |
| [core/Opportunities.md](core/Opportunities.md)                             | All Opportunity cards by type (BD/Cyberware/Weapon): cost, requirement, seized effect                                                                                                                          | Core Box + *F&O* + *Vehicles Module*                 |
| [modules/Scavengers-Opportunities.md](modules/Scavengers-Opportunities.md) | Scavengers-only disruption deck (4 cards × 2 copies): effects that apply to all other players                                                                                                                  | *Gang Wars*                                          |
| [modules/Engrams.md](modules/Engrams.md)                                   | Engram cards (2): Johnny Silverhand, Alt Cunningham — seized for 1 Corporate Secret, persistent ability effects                                                                                                | *Engrams Module*                                     |
| [core/Net-Track.md](core/Net-Track.md)                                     | Net Track: all 6 spaces — Landing effects, Depth Danger values (zone-wide), Consequences, Single-Player replacement effect                                                                                     | Core Box                                             |
| [modules/Vehicles.md](modules/Vehicles.md)                                 | All 10 Motor Pool Vehicle cards + Delamain No. 21: cost, verbatim ability text                                                                                                                                 | *Motor Pool* / *Vehicles Module*                     |
| [modules/Fixers.md](modules/Fixers.md)                                     | All 7 Fixer Effect Cards: district, verbatim effect text, summary table                                                                                                                                        | Special Fixers Module                                |

### Tips

- **Story components** — each Story file cross-references its component files (`stories/components/`). Load them together when resolving Story-specific rules.
- **Expansion content** — the Files table above lists which expansion each file belongs to. If you are playing without an expansion, skip its files.
- **Verbatim text vs. summary** — most files contain verbatim text reproduced from cards and dashboards. The exception is `Rules.md`, which is a structured summary with worked examples. Use both when resolving edge cases.

---

## Coverage by Expansion

| Expansion               | Gangs added                                      | Content documented                                                                   |
|-------------------------|--------------------------------------------------|--------------------------------------------------------------------------------------|
| **Core Box**            | Maelstrom,  Tyger Claws, Valentinos, Voodoo Boys | Rules, Board, Combat Cards, most Edgerunners, Opportunities, Night City Tour         |
| **Exclusive Edition**   | 6th Street                                       | core/Gang-Abilities.md                                                               |
| **Families & Outcasts** | Aldecaldos, Wraiths                              | core/Gang-Abilities.md, core/Game-Board.md (Badlands), core/Opportunities.md         |
| **Gang Wars**           | The Mox, Scavengers, Animals                     | core/Gang-Abilities.md, modules/Scavengers-Opportunities.md                          |
| **Motor Pool**          | — (Edgerunner + Vehicle cards)                   | core/Edgerunners.md (Claire Russell); modules/Modules.md (Motor Pool Module)         |
| **Side Gig**            | — (Edgerunner cards)                             | core/Edgerunners.md (Shaitan, Spider Murphy)                                         |
| **Vehicles Module**     | —                                                | core/Opportunities.md (Vehicle-linked cards); modules/Modules.md (Motor Pool Module) |

---

## Raw File Links

> **For AI use:** This list confirms which raw GitHub URLs actually exist in this repository.
> When constructing a link to a file, verify it against this list before using it.

- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/README.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/FAQ.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/ICONS.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/core/Rules.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/core/Components.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/core/Map.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/core/Game-Board.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/core/Gang-Abilities.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/core/Combat-Cards.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/core/Edgerunners.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/core/Opportunities.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/core/Net-Track.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/modules/Modules.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/modules/Single-Player.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/modules/Engrams.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/modules/Fixers.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/modules/Scavengers-Opportunities.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/modules/Vehicles.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/stories/INDEX.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/stories/Story-Tutorial.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/stories/Story-Night-City-Tour.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/stories/Story-The-Cost-of-Success.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/stories/Story-Subtle-Warfare.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/stories/Story-An-Inconvenient-Gift.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/stories/Story-Heist-Plan.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/stories/Story-Reform-Time.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/stories/Story-Net-Protection.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/stories/Story-Land-Grab.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/stories/Story-Motorized-Rage.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/stories/Story-Weapons-Expo.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/stories/components/Policy-Cards.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/stories/components/Behind-the-Curtain-Tile.md
- https://raw.githubusercontent.com/BG-Knowledge/CP2077-GON-KNOWLEDGE-BASE/main/stories/components/Retaliation-Cards.md
