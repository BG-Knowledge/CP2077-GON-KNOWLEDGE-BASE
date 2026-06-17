# Cyberpunk 2077: Gangs of Night City — Behind the Curtain Tile

> **Used in:** [Story: Net Protection](../Story-Net-Protection.md)

The **BEHIND THE CURTAIN** tile is placed over THE NET board section at story setup.
It replaces the standard linear 6-space Net Track with a **branching node network** for
the duration of the story.

---

### Tile Legend

| Symbol                     | Meaning                                                                                               |
|----------------------------|-------------------------------------------------------------------------------------------------------|
| `👁` on an edge            | Opportunity Lookup path. Peek at 1 facedown Opportunity card in the market when traversing this edge. |
| `+1SC` / `+2SC` on an edge | Gain 1 or 2 Street Cred when traversing.                                                              |

---

### SAFE AREA

The single node at the top of the tile. All Net trackers begin here at setup.

A player's Net tracker returns to the **SAFE AREA** immediately if they have no friendly Netrunners
in play at any point.

> Being in the SAFE AREA has no Depth Danger and no landing effect — it is outside all zones.

---

### Depth Danger by Zone

| Zone     | Depth Danger | Standard track |
|----------|:------------:|----------------|
| Yellow   |      5       | 4              |
| Orange   |      6       | 5              |
| Red      |      8       | 7              |

*All values are higher than the standard track — Netruns are riskier in this story.*

---

### Node Graph

Node landing effects are labeled inline.
Edge annotations: `👁` = peek at 1 Opportunity; `+1SC` / `+2SC` = gain Street Cred when traversing.

```
             [SAFE AREA]
              │   │
  ─────────── │   │ ───────── Yellow (Depth Danger 5) ──────
              │   │
              │   └─ [Y1]  each opponent discards 1 random Combat card
              │
            [Y2] ──────👁──────────── [Y3]
                                       ││
  ──────────────────────────────────── ││ ─ Orange (Depth Danger 6)
            [O1] ──────────────────────┘│
      Techie builds 2 Drones            │
                                   ┌──[O4]
                                   │    │
                                   │  [O3]  move any 2 units in play
            [O2] ──────👁──────────┘
              │
  ─────────── │ ──────────────── Red (Depth Danger 8) ───────
            [R1] ──────👁────── [R2]  kill 1 opposing Netrunner
              │
            [R3] ────👁+1SC──── [R4]
                                  │
              ┌──────── 1SC ──────┘
              │
            [R5] ────👁+2SC──── [R6]
```

---

### Adjacency List

`*` = dead end (no path deeper).  Edge effects in parentheses apply when traversing that edge.

| Node      | Neighbors                 | Landing effect                              |
|-----------|---------------------------|---------------------------------------------|
| SAFE AREA | Y1, Y2                    | —                                           |
| Y1 `*`    | SAFE AREA                 | Each opponent discards 1 random Combat card |
| Y2        | SAFE AREA, Y3 `(👁)`      | —                                           |
| Y3        | Y2 `(👁)`, O1, O4         | —                                           |
| O1 `*`    | Y3                        | Techie builds 2 Drones                      |
| O4        | Y3, O2 `(👁)`, O3         | —                                           |
| O2        | O4 `(👁)`, R1             | —                                           |
| O3 `*`    | O4                        | Move any 2 units in play                    |
| R1        | O2, R2 `(👁)`, R3         | —                                           |
| R2 `*`    | R1 `(👁)`                 | Kill 1 opposing Netrunner                   |
| R3        | R1, R4 `(👁+1SC)`         | —                                           |
| R4        | R3 `(👁+1SC)`, R5 `(1SC)` | —                                           |
| R5        | R4 `(1SC)`, R6 `(👁+2SC)` | —                                           |
| R6 `*`    | R5 `(👁+2SC)`             | —                                           |