# Cyberpunk 2077: Gangs of Night City — Core Rules

> **Publisher:** CMON (licensed by CD PROJEKT RED) · **Designers:** Andrea Chiarvesio, Eric M. Lang, Alexio Schneeberger, Francesco Rugerfred Sedda  
> **Players:** 1–4 (5 with the *Families and Outcasts* expansion) · **Age:** 14+ · **Playtime:** 90–120 min  
> **Source of record:** Official CMON Rulebook (`resources.cmon.com/Rulebook.pdf`)
>
> This file covers core mechanics only. For Stories see [`stories/INDEX.md`](../stories/INDEX.md), for Modules see [`Modules.md`](../modules/Modules.md), for Single-Player mode see [`Single-Player.md`](../modules/Single-Player.md).

---

## Table of Contents

1. [Game Objective](#1-game-objective)
2. [The Game Board](#2-the-game-board)
3. [Gangs and Dashboards](#3-gangs-and-dashboards)
4. [Units](#4-units)
5. [Unit Rules](#5-unit-rules)
6. [Core Concepts](#6-core-concepts)
7. [Setup](#7-setup)
8. [Turn Structure](#8-turn-structure)
9. [Turn Type: Activate](#9-turn-type-activate)
10. [Turn Type: Reclaim](#10-turn-type-reclaim)
11. [End of Game and Winning](#11-end-of-game-and-winning)
12. [Quick Reference Summary](#12-quick-reference-summary)
13. [Common Slang Glossary](#13-common-slang-glossary)
14. [Sources](#14-sources)

> For a full component list see [`Components.md`](Components.md).

---

## 1. Game Objective

1 to 5 players each control a **Gang** competing for dominance over the criminal underworld of Night City. Players recruit units, claim territory, fight rival gangs in the streets ("the meat") and in cyberspace ("the Net"), seize underground deals, and hire mercenaries (Edgerunners).

The central victory currency is **Street Cred**, tracked on the Street Cred track. Most actions, firefights, opportunities, and netruns generate Street Cred.

**The game ends** at the end of a player's turn when either:

- A Gang reaches or surpasses **25 Street Cred**, OR
- A **Story Epilogue** condition ends the active Story.

Unless a Story Epilogue says otherwise, the Gang with the **most Street Cred wins**. If multiple Gangs are tied on any winning condition, **nobody wins** — there is no shared victory.

---

## 2. The Game Board

The board represents **Night City**, divided into **6 Districts**. Named Districts referenced in the rules include: **Watson, Westbrook, Heywood, City Center, Pacifica/Santo Domingo region** (district names follow the Cyberpunk 2077 map). Each District has a name, a logo, and printed **District Rewards**.

Key board zones:

- **Districts (6):** Where most gang interactions happen. Adjacency = two Districts sharing a border.
- **Points of Interest (POIs):** Locations *inside* Districts that gangs can control for benefits. Three types: **Fixer, Business, Data Fortress** (see §6).
- **The Net:** Overseen by NetWatch. Where Netrunners make "runs" and earn perks. Each depth has its own **Depth Dangers** (color-coded Yellow → Orange → Red) with escalating consequences for failing a netrun. See [`Net-Track.md`](Net-Track.md) for the full space reference.
- **Opportunities Market:** Holds the Opportunity deck and the face-up Opportunity cards on offer.
- **Edgerunners Market:** Holds the Edgerunner deck and the face-up Edgerunner cards on offer.
- **Combat Upgrade Deck slot:** Where players draw Combat Upgrade cards.
- **Story Card slots:** Where active Story cards are placed.
- **Street Cred Track:** Tracks each gang's Street Cred.
- **Player-count icon:** Indicates which board side to use for the current player count.

For a full reference of Districts, POIs per board side, and District Rewards, see [`Map.md`](Map.md).

---

## 3. Gangs and Dashboards

Each Gang is **asymmetric**, with its own units, components, and a unique playstyle. The dashboard tracks Action discs and unbuilt Hideouts.

The **Gang Dashboard** contains:
- The Gang name and member illustrations
- The Gang's **Starting District** indicator
- **Activate area** (where unused Action discs sit) and **Reclaim area** (where spent discs go)
- **Unbuilt Hideouts** slots — each slot shows the Street Cred gained when that Hideout is built
- **Gang Unique Abilities** — vary per gang; some require unique components (e.g. Maelstrom's Rage token, 6th Street's Patriot tokens)

The five core-box gangs are: **Maelstrom, 6th Street, Valentinos, Voodoo Boys, Tyger Claws.**

For complete verbatim dashboard text, unique abilities, action disc sets, and playstyle notes for all 10 gangs, see [`Gang-Abilities.md`](Gang-Abilities.md).

---

## 4. Units

### 4.1 Basic Units (three classes)

Every gang fields three classes of basic unit:

| Class         | Primary Function                                                 |
|---------------|------------------------------------------------------------------|
| **Solo**      | Initiate **Firefights** to remove opposing units.                |
| **Techie**    | Build **Drones**, seize **Opportunities**, hire **Edgerunners**. |
| **Netrunner** | Attempt **Netruns** for Corporate Secrets and other effects.     |

Each class is activated by spending its matching Action disc (see §9).

### 4.2 Special Unit: Drones

- Drones are a special unit associated with **Techies**.
- Drones **move independently** of Techies — they may be moved into Districts with no Techie present.
- Drones **activate with Techies** during the *Activate Techies* action.
- Drones are **built** when: a Techie is recruited during a Reclaim; a **Techie Edgerunner** is hired; or an effect instructs it.
- **Limitations:**
  - Drones can **never** occupy a Point of Interest.
  - A Drone with **no friendly non-Drone unit** in its District is **immediately lost** and returns to the reserve.
- Drones **count** toward the total number of units in a District (relevant for Presence/Dominance).
- Drones **do not count** toward the number of units a player may recruit during a Reclaim.

### 4.3 Special Unit: Edgerunners

Edgerunners are unique mercenary units hired from the Edgerunner Market via a **Fixer** POI (using the *Activate Techies* action). Each Gang can hire a **maximum of 3 Edgerunners**.

- Most Edgerunners are typed as **Solo, Techie, or Netrunner** and activate exactly like that class (e.g. a Techie Edgerunner activates with the Techie action and also builds a Drone when hired/recruited).
- **Specialist Edgerunners** do **not** belong to the three classes. They have **unique activation triggers** printed on their cards, plus special active or passive abilities that only function while the Edgerunner is in play.

**Example — Rogue (Specialist):** Costs 2 Eurodollars to recruit. Only moves when a friendly unit occupies a Point of Interest. Awards 2 Street Cred at the end of the player's Reclaim if they control a POI **and** Rogue is in play.

For complete card text of all 49 Edgerunners, see [`Edgerunner-Cards.md`](Edgerunners.md).

---

## 5. Unit Rules

- **Friendly unit:** A unit belonging to the active player.
- **Opposing unit:** A unit controlled by another gang.

### Movement
- When allowed to move a unit, it may move to any **adjacent District** (Districts sharing a border), and/or **into or out of a POI** in its own District or in the adjacent District it moves into.
- When moving multiple units, each may be moved **independently**.
- Solo / Techie / Netrunner **Edgerunners move when their matching class moves.** Specialist Edgerunners have their own movement triggers.

### Losing Units
- All killed units (including Drones and Edgerunners) are **lost**.
- Lost units return to their owner's **reserve**, unless stated otherwise.

### Converting Units
- When an effect **converts** a unit, the active player chooses **1 opposing basic unit in play** and replaces it with **1 basic unit of the same class** from their own reserve.
- The replaced unit goes back to the opponent's reserve.
- A player **cannot convert** a unit if they have no basic unit of the same class available in their reserve.
- If the replaced unit was in a POI, the new unit now occupies that POI.

---

## 6. Core Concepts

### In Play / Removed from the Game
- **In play:** A unit, figure, or component located within a District on the board.
- **Removed from the game:** Separated from the player's reserve and unusable for the rest of the game (returned to the box). This is distinct from being "lost" (which returns to the reserve).

### Resources

Three resource types (all unlimited; spent resources return to the pool):

| Resource               | Description                                                                                                                                                                    |
|------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Eurodollars (€$)**   | The official currency of Night City.                                                                                                                                           |
| **Contraband**         | Containers of illegal material (cyberware, weapons, braindances, etc.).                                                                                                        |
| **Corporate Secrets**  | Classified files. A **wild resource**: 1 Corporate Secret may be spent in place of 1 Eurodollar **or** 1 Contraband. (Some Stories add extra ways to spend Corporate Secrets.) |

### Combat Cards
- Used during **Firefights**.
- Always have a **Firepower value** and a **Street Cred Condition**.
- Every player begins with the same **4 Starting Combat Cards** (Cyberpsychosis, Short Circuit, Subdermal Armor, Crusher).
- Starting cards can be replaced over the game with stronger **upgraded** Combat cards (via the *Upgrade a Combat Card* action). Most upgraded cards carry **special effects** that trigger during specific Firefight steps (Reveal, Compare, or Casualties).
- **Hand refresh rule:** When a player has **no Combat cards left in hand** (after a Firefight or after being forced to discard outside a Firefight), they retrieve **all** their played Combat cards back from their personal discard pile.
- Discard piles are **public information**.

For complete card text of all Combat cards, see [`Combat-Cards.md`](Combat-Cards.md).

### Opportunity Cards
- Underground deals seized with **Contraband** via a **Business** POI. They often have extra **requirements** (e.g. Presence/Dominance in a District, control of a POI).
- Grant **Street Cred** plus extra rewards when seized.
- Three types: **Braindance Deals, Cyberware Deals, Weapon Deals.**

For complete card text, see [`Opportunities.md`](Opportunities.md).

### Points of Interest (POIs)
A POI is a location inside a District that can be occupied by a **single basic unit or a single Edgerunner** (never a Drone). Any non-Drone unit class can occupy any POI type. Three types:

| POI               | Benefit                                                    |
|-------------------|------------------------------------------------------------|
| **Fixer**         | Hire Edgerunners (during Activate Techies).                |
| **Business**      | Seize Opportunities (during Activate Techies).             |
| **Data Fortress** | Provides Corporate Secrets when Netrunners start a Netrun. |

POI occupation rules:
- A unit can occupy a POI **in its own District** without entering an adjacent District, or **in an adjacent District it moves into**.
- Units **cannot** occupy a POI already occupied by **any** other unit — including friendly units.

### Presence and Dominance
These determine the rewards gained during a Reclaim, and satisfy some Opportunity requirements.

- **Presence:** Having **at least 1 unit** in a District. *(Hideouts alone do NOT grant Presence.)* Drones **do** count as units for Presence.
- **Dominance:** A gang has Dominance in a District when it has **both**:
  1. A **Hideout** in the District, **AND**
  2. The **most units** in the District (sum of all basic units, Drones, and Edgerunners).
- **Contested Dominance:** If multiple players are tied for the most units in a District, **no one** has Dominance there; they each have only Presence.

> **Worked example (City Center):** John has 3 units (2 basic + 1 Drone) and a Hideout. Alice has only a Hideout (no units). Morgan has 3 units but no Hideout. Result: **No one has Dominance.** Morgan has only Presence (no Hideout). John has only Presence (his Hideout doesn't help because he doesn't have *more* units than Morgan — they're tied). Alice has neither Presence nor Dominance (a Hideout alone gives nothing).

---

## 7. Setup

> *Single-player setup is different — see [`Single-Player.md`](../modules/Single-Player.md).*

1. **Game Board:** Place it with the side matching the player count face-up.
2. **Token & Dice Pools:** Create separate pools for Eurodollars, Contraband, and Corporate Secrets. Place them with the 2 NetWatch dice within everyone's reach.
3. **Choose Gangs & Components:** Each player takes a Gang and all its components, plus the 4 Starting Combat cards (Cyberpsychosis, Short Circuit, Subdermal Armor, Crusher) and a Turn Summary card.
4. **First Player:** The player who has logged the most hours in the *Cyberpunk 2077* video game goes first; otherwise choose randomly.
5. **Starting Resources:** Going clockwise, each player receives resources by turn order:

   | Seat | Eurodollars | Contraband |
   |------|-------------|------------|
   | 1st  | 2           | 1          |
   | 2nd  | 2           | 1          |
   | 3rd  | 2           | 2          |
   | 4th  | 2           | 2          |
   | 5th* | 2           | 3          |

6. **Place Gang Components:**
   - Place the Gang's **Street Cred** and **Net** tokens on their starting spaces on the board.
   - In the **Starting District** (shown on the dashboard), place: **1 Hideout, 1 Solo, 1 Techie, 1 Netrunner, 1 Drone.** Units must be placed **outside** POIs.
   - On the dashboard: the **3 remaining Hideout tokens** and all **6 Action discs**.
   - In the personal reserve: all remaining units/tokens (**2 Solos, 2 Techies, 2 Netrunners, 3 Drones**).
7. **Set Up Card Decks:** Shuffle the Opportunity, Edgerunner, and Combat Upgrade decks separately; place them face-down on their board spaces. Fill the Opportunity and Edgerunner market slots, revealing each card face-up.
8. **Choose a Story:** Select a Story; place its contents face-down near the board; reveal its Introduction card and follow its setup.
   - **First game:** Use the **Tutorial Story** — place the Tutorial card in the first Story slot. It avoids unusual game-changing Story rules.

---

## 8. Turn Structure

The game proceeds in clockwise turns, starting with the first player, until an end-game condition triggers.

On each turn, the active player chooses **one** of two turn types:

- **ACTIVATE** — Spend Action discs to activate units/effects, build Hideouts, and upgrade Combat cards.
- **RECLAIM** — Restore spent Action discs, gain District resources, and recruit new units.

---

## 9. Turn Type: Activate

During an Activate turn, the player may take **1 or 2 actions**. An action is taken by **sliding its Action disc from the Activate area into the Reclaim area** on the dashboard, then performing its effect.

**Actions must be performed one at a time** — fully resolve the current action before starting the next.

The 6 Action discs:

| Disc      | Action                                        |
|-----------|-----------------------------------------------|
| Solo      | Activate Solos                                |
| Techie    | Activate Techies                              |
| Netrunner | Activate Netrunners                           |
| Hideout   | Build a Hideout                               |
| Upgrade   | Upgrade a Combat Card                         |
| Wild      | Take any action (regardless of disc position) |

> Because you have 6 discs but spend at most 2 per Activate turn, you periodically need to **Reclaim** (§10) to slide spent discs back.

### 9.1 Action: Activate Solos

> **Usable only if the player has a Solo unit in play.**

1. Move any number of your Solos (including Solo Edgerunners) that are in play.
2. Then you may **trigger one Firefight** in a single District containing a friendly Solo and at least one opposing unit.

> Only **1 Firefight per Solo Action disc**, even if multiple Districts qualify.

#### Resolving a Firefight

Firefights are decided by **Firepower from Combat cards**, not unit count. **Units do not add Firepower unless specified.** All players with **any unit** in the District are involved.

**Step-by-step:**

1. **Swap (initiator only):** The initiator may swap any opposing units occupying any number of POIs in the District with their own Solos. *(This pulls defenders out of POIs into the open fight and puts your Solos into the POIs.)*
2. **Choose Cards:** Each involved player secretly selects 1 Combat card from hand and places it face-down.
3. **Reveal:** All players reveal simultaneously. Cards with **Special Effect: Reveal** trigger now.
4. **Compare:** Sum each player's total Firepower (Combat card Firepower + any applicable Gang/Edgerunner ability + active Story modifiers). Cards with **Special Effect: Compare** trigger now.
5. **Casualties:** Every player with the **highest Firepower (including ties)** loses **no** units. Every other involved player must **sacrifice 1 friendly unit** in the District (lost to reserve, unless stated otherwise). Cards with **Special Effect: Casualties** trigger now.
6. **Street Cred Conditions:** All players check their played Combat card; they gain any indicated Street Cred — **even if they lost the Firefight or have no units left** in the District.
7. **Discard:** All players discard their played Combat card face-up to their personal discard pile.

> **Hand reset:** If a player has used their last Combat card, they immediately take **all** their played cards back from their discard pile into hand.

> **Worked example:** Alice initiates in Westbrook. She swaps her Solo with Nancy's Techie that was in the POI. Alice, Nancy, and Morgan all have units there → all three are involved. John is not (Hideouts aren't units). Played cards: Alice = Crusher (3 Firepower), Nancy = Cyberware Malfunction (2), Morgan = Tsunami Ashura (4). Morgan has the highest → loses nothing. Alice and Nancy each lose a unit. (Tsunami Ashura would have let Morgan choose which units they lose, but Cyberware Malfunction cancels that.) Nancy chooses to lose a Drone; Alice loses her Solo. Street Cred: Morgan gains 1; Nancy gains 3 (from Alice's lost Solo, per her card's condition); Alice gains 0 (she lost a unit).

### 9.2 Action: Activate Techies

> **Usable only if the player has a Techie unit in play.**

1. Move any number of your Techies (including Techie Edgerunners) **and Drones** in play.
2. Then, depending on POIs controlled, choose **one**:
   - **Seize 1 Opportunity** — if you control a **Business** POI, **OR**
   - **Hire 1 Edgerunner** — if you control a **Fixer** POI.

> If you control neither required POI, you skip both. If you control **both** a Business and a Fixer, you must still choose **only one** card from **one** market.

#### Seizing an Opportunity
Requires control of a **Business** POI.
1. Choose an Opportunity card from the Market and **pay its cost** (in Contraband, or Corporate Secrets as wild).
2. Move it face-up next to your dashboard.
3. Gain the rewards in its "when seized" section.

> You can only seize an Opportunity if you **already satisfy its requirements** (e.g. required Presence/Dominance/POI).

> **Worked example:** Morgan controls a Business POI and has 2 Contraband, but no other POIs. Of the market (Synthcoke Deal, Cyberfashion Upgrades, Bodyshoppe™ Cybertuning), he can only afford & qualify for the **Synthcoke Deal**. He takes it, gaining 2 Street Cred total (1 for this deal + 1 for a previously seized Organitskaya BD), and Synthcoke Deal also lets him move up to 3 friendly units.

#### Hiring an Edgerunner
Requires control of a **Fixer** POI. Max **3 Edgerunners** per gang.
1. Choose an Edgerunner from the Market and **pay its cost**.
2. Move the card next to your dashboard; attach one of your **color bases** to its figure and place the figure in a District where you have a **Hideout**, **outside** any POI.
3. A **Techie Edgerunner also builds a Drone** when hired.

> Edgerunner and Opportunity market slots are **only refilled at the end of the player's turn.**

### 9.3 Action: Activate Netrunners

> **Usable only if the player has a Netrunner unit in play.**

1. Move any number of your Netrunners (including Netrunner Edgerunners) in play.
2. Then **start a Netrun**.

#### Starting a Netrun

> You do **not** need to occupy a Data Fortress POI to start a Netrun.

1. Gain **1 Corporate Secret for each Data Fortress POI** you control.
2. **Advance your Net token** on the Net track by an amount from **1 up to the number of friendly Netrunners in play** (including Netrunner Edgerunners), **minimum 1**. (With 3 Netrunners, advance 1, 2, or 3 spaces — you may **not** stay put.) If you reach the **last Net space**, stop there regardless of how many more spaces you could move.
3. You **may** apply the effect printed on the space you land on.
4. **Roll both NetWatch dice.** If the result is **equal to or less than** the current **Depth Danger** value, you **immediately suffer** that space's listed consequences.
5. If you reached the **last** Net space, **reset** your Net token to the Start after resolving.

For all space effects, Depth Danger values, and consequences by zone, see [`Net-Track.md`](Net-Track.md).

> **Worked example:** Nancy starts a Netrun. She controls the Data Fortress in Watson → gains 1 Corporate Secret. She has 2 Netrunners, so she advances 1 or 2 steps; she moves 2 (landing on space 2, Yellow zone) and applies that space's effect: an opponent of her choice discards 1 random Combat card. She rolls the NetWatch dice and gets a 6 — the Yellow zone Depth Danger is 4, so she is safe.

### 9.4 Action: Build a Hideout

Build one Hideout. **Cost: 2 Eurodollars**, regardless of how many Hideouts you already own. Hideouts are required for **Dominance** and increase **unit recruitment** during a Reclaim.

1. Pay 2 Eurodollars.
2. Take the **left-most** Hideout token from your dashboard and place it in any District that **doesn't already** contain a Hideout of yours.
3. Gain Street Cred equal to the value printed on the dashboard slot the token came from.

> You may build a Hideout in a District where you have no Presence (and even where other gangs have Hideouts). A unit is **not** required to build a Hideout there.

### 9.5 Action: Upgrade a Combat Card

Upgrade one of your Combat cards. Performed **in secret** (no other player sees what you drew, kept, or removed).

1. Spend **1 Contraband**.
2. Draw **2** Combat Upgrade cards. Keep **1**; return the other to the **bottom** of the Combat Upgrade deck.
3. Choose **1 Combat card from your hand** (not the discard pile) and **remove it from the game**. This may be the card you just drew.

> **Worked example:** John spends 1 Contraband and draws Second Heart and Stephenson Tech MK.4. His hand currently holds only Crusher (his other cards are in his discard pile). He keeps Stephenson Tech MK.4, returns Second Heart to the bottom of the deck, and removes Crusher from the game.

### 9.6 Action: Wild

Perform **any** of the above actions, **regardless of where the corresponding Action disc currently sits** on your dashboard.

### 9.7 End of an Activate Turn

After resolving your 1–2 actions, **refill** any empty **Edgerunner** and **Opportunity** market slots from their decks.

---

## 10. Turn Type: Reclaim

A Reclaim refreshes spent Action discs, gains District rewards, and recruits new units.

> You **cannot** Reclaim if **no Action discs have been spent** — *unless* you have no units in play **and** no resources in reserve.

Perform in this order:

1. **Refresh discs:** Move all Action discs from the Reclaim area back to the Activate area.
2. **Gain District resources:** For each District, check your status:
   - **Presence only:** Choose and gain **only 1** of that District's rewards.
   - **Dominance:** Gain **ALL** of that District's rewards.
3. **Recruit units:** For **each Hideout you have on the board**, place **1 basic unit or Edgerunner unit** from your reserve into play.
   - Recruited units **must** be placed in a District containing your Hideout (distributed as you like), **never directly into a POI.**
   - Each recruited **Techie (incl. Techie Edgerunner) also places 1 Drone** in the District it was recruited in. *(Drones don't count toward the recruitment limit.)*
   - If your reserve is empty, you recruit nothing.

> **Used Combat cards are NOT taken back during a Reclaim.** They only return when a player uses their last card in a Firefight or is forced to discard their last card outside a Firefight.

---

## 11. End of Game and Winning

The game ends at the **end of a player's turn** when either:

- A Gang **reaches or surpasses 25 Street Cred**, OR
- A **Story Epilogue** condition triggers, ending the current Story.

**Winner:** Unless a Story Epilogue specifies otherwise, the Gang with the **most Street Cred** wins.

**Tie:** If multiple Gangs are tied for any winning condition, **no one wins** — play another game to settle it.

> If no Epilogue has been revealed, the game ends **immediately** when a player reaches 25 Street Cred.

---

## 12. Quick Reference Summary

### Turn Choice: ACTIVATE *or* RECLAIM

**ACTIVATE — spend 1 or 2 Action discs (slide disc Activate → Reclaim), resolve one at a time:**

- **Activate Solos** *(needs a Solo in play)* — Move any Solos; then optionally trigger 1 Firefight.
  *Firefight:* (1) initiator may swap opposing POI units with own Solos → (2) all involved play 1 card face-down → (3) Reveal (Reveal effects) → (4) Compare Firepower (Compare effects) → (5) Casualties: highest (incl. ties) safe, others lose 1 unit (Casualties effects) → (6) check Street Cred Conditions → (7) discard. *Empty hand → take back discard pile.*
- **Activate Techies** *(needs a Techie in play)* — Move any Techies + Drones; then either **Seize 1 Opportunity** (needs Business POI) **or** **Hire 1 Edgerunner** (needs Fixer POI; max 3 Edgerunners).
- **Activate Netrunners** *(needs a Netrunner in play)* — Move any Netrunners; then Netrun: (1) +1 Corporate Secret per Data Fortress → (2) advance Net 1–(# Netrunners), min 1 → (3) optional landing-space effect → (4) roll 2 dice; if ≤ Depth Danger, suffer consequences → (5) if at last space, reset.
- **Build a Hideout** — Pay 2 Eurodollars; place left-most Hideout into a District without your Hideout; gain its slot's Street Cred.
- **Upgrade a Combat Card** — Pay 1 Contraband; draw 2 upgrades, keep 1 (other to bottom); remove 1 card from hand from the game (done secretly).
- **Wild** — Any action, ignoring disc position.

**End of Activate:** Refill Edgerunner & Opportunity markets.

**RECLAIM:**
1. Move all spent Action discs back to Activate area.
2. District rewards: **Dominance → all rewards; Presence only → choose 1.**
3. Recruit 1 unit per Hideout on the board (Techies also build a Drone). No unit goes directly into a POI.

### Key Numbers
- Hideout cost: **2 Eurodollars**
- Combat upgrade cost: **1 Contraband**
- Max Edgerunners per gang: **3**
- Win threshold: **25 Street Cred**
- Starting units per gang: 3 Solos / 3 Techies / 3 Netrunners / 4 Drones / 4 Hideouts / 6 Action discs / 4 starting Combat cards
- Starting on board: 1 each of Solo/Techie/Netrunner + 1 Drone + 1 Hideout; rest in reserve.

---

## 13. Common Slang Glossary

Terms used in Story cards and flavor text (drawn from the Cyberpunk 2077 universe):

- **A.I.** — Artificial Intelligence, usually controlled by a megacorp.
- **Bennie** — An out-of-towner (syn. Gaijin).
- **Biz** — Business; crime.
- **Blazed / Blazing** — Angry, furious.
- **Booster** — A gang member.
- **Borg** — A heavily body-modified person.
- **Braindance (BD)** — Interactive virtual-reality entertainment.
- **Choom / Choomba / Choombatta** — Friend, buddy.
- **Chop** — A credit chip.
- **Corp / Corpo** — A corporation.
- **Corpse** — A corporate employee or executive.
- **Cyberpsychosis** — Psychotic aberration from excessive cyberware use.
- **Cyberware** — Cybernetic/bionic implant augmenting or replacing a body function.
- **Chrome** — Generic reference to cyberware/appearance enhancement.
- **Deckhead / Chairjock** — A Netrunner.
- **Delta** — To leave quickly; to hurry.
- **Drone** — Light, agile machine.
- **Eddies (€$)** — Eurodollars.
- **Edgerunner** — Someone living on the fringe via illegal acts.
- **Fixer** — Information broker / fence / go-between for illegal goods.
- **Flatline** — Brain death (often from black ICE during a netrun).
- **Gonk** — An idiot, fool.
- **ICE** — Intrusion Countermeasures Electronics (security software).
- **Iron** — Weapons, guns. **Big Iron** — heavy weapons/vehicles.
- **MaxTac** — Maximum-force tactical police division.
- **Net** — Cyberspace.
- **NetWatch** — The Net policing organization; a **NetPig** / **Watcher** is a NetWatch agent.
- **Netrun** — To interface with the Net to hack data fortresses.
- **Netrunner** — Expert cyberdeck user who covertly accesses corporate databases.
- **Nova / Preem** — Cool, awesome, premium.
- **Quickhack** ("Daemon") — A program that controls/affects surroundings.
- **Ripperdoc** — Surgeon implanting illegal/unregistered cyberware.
- **Solo** — Combat specialist for hire; a mercenary.
- **Synthcoke / Synth** — Synthetic cocaine.
- **Techie** — Technician/cybernetic specialist doing off-the-record work.
- **Zero** — To kill someone.

---

## 14. Sources

- **Official CMON Rulebook** — `https://resources.cmon.com/Rulebook.pdf` (primary source for all core mechanics).
- **CMON product page** — `https://www.cmon.com/products/cyberpunk-2077-gangs-of-night-city/`

> **Note on completeness:** All numbered rules are taken directly from the official rulebook. Gang dashboard powers are documented separately in [`Gang-Abilities.md`](Gang-Abilities.md).
