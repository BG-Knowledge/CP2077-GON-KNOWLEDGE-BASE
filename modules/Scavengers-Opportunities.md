# Cyberpunk 2077: Gangs of Night City — Scavengers Opportunity Cards

> **Expansion:** Gang Wars  
> **Gang:** Scavengers only

> **Mechanic:** When the Scavengers player seizes a standard Opportunity, they may also reveal 
> a Scavenger Opportunity card — its effect applies to **every player except the Scavengers 
> player**, then the card is removed from the game. See **SCAVENGERS OPPORTUNITIES** 
> in [`Gang-Abilities.md`](../core/Gang-Abilities.md).

Each card is included in **2 copies** (8 cards total in the deck).

All cards share the same footer line: **"Refill the market after resolving this card."**

---

## See Also

- [Standard Opportunities](../core/Opportunities.md) — Braindance Deals, Cyberware Deals, Weapon Deals (Base Game + Families & Outcasts + Vehicles Module)
- [Engrams](Engrams.md) — Engrams Module; shuffled into the Opportunity deck, seized by paying 1 Corporate Secret instead of Contraband

---

## Card List

### SCAVENGER ASSAULT

**WHEN REVEALED:**

Starting with the next player and going clockwise, each player must either:

- Discard 1 Combat card with at least 3 Firepower.
- Sacrifice 1 friendly non-Drone unit in play.

---

### SCAVENGER THEFT

**WHEN REVEALED:**

All players choose 1 Combat card from their hand. Then, reveal and compare Firepower
(cards with **?** are worth 0, ignore any Special Modifier and Street Cred Condition).
The player(s) with the **lowest** Firepower lose 2 resources from their reserve.

---

### SCAVENGER KIDNAPPING

**WHEN REVEALED:**

All players choose 1 Combat card from their hand. Then, reveal and compare Firepower
(cards with **?** are worth 0, ignore any Special Modifier and Street Cred Condition).
Players that **don't have the highest** Firepower lose 1 Street Cred and 1 non-Drone unit.

---

### SCAVENGER XBD DEAL

**WHEN REVEALED:**

Starting with the next player and going clockwise, each player must either:

- Sacrifice any number of friendly non-Drone units. Then, gain 1 Eurodollar for each unit lost.
- Lose 1 Street Cred.

---

## Design Notes

| Card                    | Mechanism                            | Currency lost by opponents               |
|-------------------------|--------------------------------------|------------------------------------------|
| Scavenger Assault       | Forced choice: card or unit          | Combat card (≥3 Firepower) **or** unit   |
| Scavenger Theft         | Compare Firepower                    | 2 resources (lowest Firepower player(s)) |
| Scavenger Kidnapping    | Compare Firepower                    | 1 Street Cred + 1 unit (non-top)         |
| Scavenger XBD Deal      | Forced choice: units or Street Cred  | Units (→ €$ each) **or** 1 Street Cred   |

**Common pattern:** Two cards use a clockwise "forced choice" structure (Assault, XBD Deal), giving
each opponent agency over which cost to pay. The other two (Theft, Kidnapping) use a hidden-reveal
Firepower comparison — mechanically identical to a mini-Firefight resolution without actually 
fighting, punishing players with weak Combat hands.

**Interaction with UNDERGROUND DEALS:** The Scavengers player is exempt from Scavenger Opportunity
effects. If a Theft or Kidnapping result would have applied to the Scavengers player
(e.g. they have the lowest Firepower), they still take no effect — the card explicitly
targets "every player except you."
