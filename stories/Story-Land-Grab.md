# Cyberpunk 2077: Gangs of Night City — Story: Land Grab

> **Story type:** Linear branching narrative with faction roles (Biotechnica / Badlands)  
> **Requires:** Badlands module

---

## Overview

Land Grab is a Biotechnica/Badlands-themed branching Story. At setup, players are assigned
faction roles — **Supporter** (allied with Biotechnica) or **Rebel** (fighting the corp).
Acts 1A and 1B run simultaneously and compete: whichever side drains 3 units first from
the Badlands determines which Act 2 is revealed. Act 2 then branches into one of three endings.

**Structure:**

```
Story → Act 1A: A Better Desert  ┐ (simultaneous, competing)
      + Act 1B: Staying Free     ┘
        │
        ├── [Act 1A reaches 3 units first]  → Act 2A: Calling for Help
        │   ├── [No units left in Badlands] → Act 3A: Rage Against the Corp
        │   └── [No Time tokens left]       → Act 3B: Our Battlefield
        │
        └── [Act 1B reaches 3 units first]  → Act 2B: Retaliation
            ├── [No Time tokens left]       → Act 3B: Our Battlefield
            └── [No units left in Badlands] → Act 3C: Our Wasteland
```

---

## Story Card

### Land Grab

> *Biotechnica's lookin' to expand their protein farms out in the Badlands. The damned corp is
> tryna offer piles of eddies to gangs that'll stay out of their way. What's the price of our
> freedom nowadays?*

**STORY SETUP**

Place 5 Flag tokens in the Badlands District. Place Supporter and Rebel tokens on this card
based on the number of players. Starting with the last player, each player takes a
token and places it near their dashboard. Then, reveal both **Act 1A** and **Act 1B**.

| Players | Number of Tokens       |
|---------|------------------------|
| 2       | 1 Supporter, 1 Rebel   |
| 3       | 2 Supporters, 1 Rebel  |
| 4       | 2 Supporters, 2 Rebels |
| 5       | 3 Supporters, 2 Rebels |

> **Erratum:** Early printings incorrectly listed the 5-player count as «2 Supporters, 3 Rebels».
> The correct value is **3 Supporters, 2 Rebels**. CMON published a [replacement marker sheet (PNP PDF)](https://www.cmon.com/wp-content/uploads/2023/06/Land-Grab-Markers-PNP.pdf)
> with the correct quantities.

---

## Acts

---

### Act 1A: A Better Desert

> *(Active simultaneously with Act 1B)*

**ACT SETUP**

Rebels ignore this card.

**NEW RULE**

During a Firefight, each Supporter player with more Firepower than every involved Rebel
player gains 1 Contraband. Then, place 1 Flag token (max 1 per Firefight) from the
Badlands on this card.

**NEXT STEP**

> *Biotechnica's got land. We got paid. Everyone's happy.*

> **There are 3 Flag tokens on this card:**

All Supporter player gains 2 Contraband. Then, discard all Act cards and reveal **Act 2A**.

---

### Act 1B: Staying Free

> *(Active simultaneously with Act 1A)*

**ACT SETUP**

Each Rebel may recruit a Solo for free.

Supporters ignore this card.

**NEW RULE**

During a Firefight, each Rebel player with more Firepower than every involved Supporter
player gains 1 Street Cred. Then, place 1 Flag token (max 1 per Firefight) from the
Badlands on this card.

**NEXT STEP**

> *They'll come back. Stay prepared.*

> **There are 3 Flag tokens on this card:**

All Rebel player gains 2 Street Cred. Then, discard all Act cards and reveal **Act 2B**.

---

### Act 2A: Calling for Help

**ACT SETUP**

In player order, each Rebel player may recruit an Edgerunner for free into the Badlands,
refilling after every hire. Place Flag tokens in the Badlands until there are 2. Place 3 Time
tokens on this card.

**NEW RULE**

At the end of each Supporter player turn, if there are no Rebels in the Badlands,
the active player gains 1 Street Cred and places 1 Flag token from the Badlands on this card.

**NEW RULE**

At the end of a Supporter ACTIVATE, discard 1 Time token from this card.

**BRANCHING**

> *No. Our freedom is worth more than this.*

> **There are no Flag tokens left in the Badlands:**

All Supporter player gains 1 Street Cred. Then, discard this card and reveal **Act 3A**.

---

> *Stand and fight! Give no quarter!*

> **There are no Time tokens left:**

All Rebel player gains 3 Street Cred. Then, discard this card and reveal **Act 3B**.

---

### Act 2B: Retaliation

**ACT SETUP**
In player order, each Supporter player may perform a free Upgrade (of Combat Card). Place
Flag tokens in the Badlands until there are 2. Place 4 Time tokens on this card.

**NEW RULE**

At the end of each Rebel player turn, if there are no Supporters in the Badlands,
the active player gains 1 Street Cred and places 1 Flag token from the Badlands on this card.

**NEW RULE**

At the end of a Rebel ACTIVATE, discard a Time token.

**BRANCHING**

> *No one takes our home from us.*

> **There are no Time tokens left:**

All Supporter player gains 1 Street Cred. Then, discard this card and reveal **Act 3B**.

---

> *We paid the price for our freedom.*

> **There are no Flag tokens left in the Badlands:**

All Rebel player gains 2 Street Cred. Then, discard this card and reveal **Act 3C**.

---

### Act 3A: Rage Against the Corp

**NEW RULES**

**NEW RULE**

Supporters cannot recruit Edgerunners.

**NEW RULE**

When a Firefight involves both Supporters and Rebels, Rebels with less
Firepower than every Supporter lose 1 Street Cred.

**STORY EPILOGUE**

> *Get out and stay out! Svoluch corporate bastards.*

> **A Rebel reaches or surpasses 25 Street Cred:**

All Rebels win the game together.

---

### Act 3B: Our Battlefield

**ACT SETUP**

All players discard their Supporter/Rebel tokens. Place 5 Time tokens on this card.

**NEW RULE**

When initiating a Firefight in the Badlands, the active player gains 1 Street Cred and adds
Firepower equal to Flag tokens in the Badlands during the COMPARE step.

**NEW RULE**

Discard 1 Time token at the end of every Firefight (not just the Badlands).

**STORY EPILOGUE**

> *No one's coming out on top of this thing. Let's head back.*

> **There are no Time tokens left:**

The Story ends and the game is over.

---

### Act 3C: Our Wasteland

**ACT SETUP**

Each Supporter sacrifices a friendly unit.

**NEW RULE**

When a Firefight involves both Supporters and Rebels, each Supporter with
more Firepower than every Rebel gains 2 Street Cred.

**STORY EPILOGUE**

> *It was hard fought but this is our home.*

> **A Rebel reaches or surpasses 25 Street Cred:**

All Rebels win the game together.
