# Project 01 — Core Gameplay Loop Document
### MonkeyForge Studio

## Purpose of This Document
This document defines the **moment-to-moment gameplay loop**, the **match structure**, and the **meta loop** surrounding matches.  
It establishes how players interact with the game on every layer: in-match, between matches, and at the menu level.

---

# 🎮 Core Match Loop (In-Match Gameplay)

## 1. Spawn & Initial Positioning
- Players begin the match on opposite sides of a platform stage.
- Each player starts with **X stocks** (default: TBD).
- A **damage percentage system** increases knockback vulnerability as players take hits.

---

## 2. Neutral Game
Players fight for advantage through:
- spacing  
- movement mixups  
- aerial approaches  
- dashes and jump-cancels  
- transformation feints  
- baiting and whiff punishing  

Winning neutral (landing the first clean hit) grants:
- a short guaranteed follow-up  
- additional combo potential based on player skill  
- access to transformation-based mixups and aerial extensions  

The game does not force long combos — players earn them through skill, timing, and reads.

---

## 3. Advantage State (Combo & Pressure)
After winning neutral, the attacker:
- executes short guaranteed chains  
- pressures with aerial movement  
- uses transformation switching to alter combo routes  
- forces dodges or defensive actions  
- attempts to push the opponent toward the stage edge  

Transformation switching during combos is possible but high difficulty due to:
- short transformation animation  
- dash cooldown activation  

This creates high-skill routing opportunities without overpowering transformation cancels.

---

## 4. Disadvantage & Defense
The defending player attempts to escape through:
- directional influence  
- dodges  
- fast-fall options  
- transformation feints (if safe)  
- wall jumps  

Mistakes are punished quickly due to the aggressive pacing.

---

## 5. Offstage Play & Edgeguarding
Offstage combat is **high-risk, high-reward**:
- Limited wall jumps prevent infinite recoveries (unlike Brawlhalla).  
- Skilled players can secure early kills with edgeguards.  
- Overextending leads to self-KOs, making reads and timing crucial.

Offstage play is a major skill expression area.

---

## 6. Stock Loss, Reset, and Momentum
When a player is knocked off the stage:
- They lose one stock.  
- Both players reset to neutral positions.  
- Momentum carries over, as damage % resets per stock.

---

## 7. Ultimate Form Activation
When a player reaches their **last stock**, they gain access to their **Ultimate Form**.

- The Ultimate Form Button toggles the mode on/off.
- Returning to a previous base form requires switching back through the transformation button.
- Ultimate Form is a fusion of both base forms:
  - faster  
  - stronger  
  - increased range or extended attacks  
  - retains the “feel” of both forms  

Ultimate Form enhances comeback potential while still requiring strategic timing.

---

## 8. Items (Competitive Core Mode)
Certain offensive items appear as part of the match loop:
- **Bomb**: Explodes on first collision (does not bounce).  
- **Knockback Ball**: High knockback projectile.  
- **Mine**: Sticks to surfaces and detonates on contact.  

Items add layers of control, risk, and creative conversions.

---

## 9. Win Condition
The match ends when:
- All opposing players lose their stocks.

Victory rewards:
- Ranking progress (if in ranked mode)  
- Match history updates  
- XP or cosmetic-related meta rewards (TBD)

---

# 🧭 Between-Match Loop (Menu → Match → Menu)

## 1. Main Menu Flow
- **Play**
  - 1v1 Ranked  
  - 2v2 Ranked  
  - 1v1 Casual  
  - 2v2 Casual  
  - 3–8 Player Free-for-All  
  - BR Mode (Battle Royale — secondary mode, not expanded here)
  - Local Multiplayer  
- **Training Mode**
- **Character Select**
- **Settings**
- **Profile / Stats**

---

## 2. Character Select Loop
Player chooses:
1. Character  
2. Skin or palette  
3. (Later) Possible cosmetic customization  
4. Confirms match settings  

---

## 3. Post-Match Loop
After each match:
- Results screen  
- XP or cosmetics progression (TBD)  
- Ranked rating changes (if applicable)  
- Option to rematch  
- Return to menu  

---

# 🏛 Meta Loop (Progression Outside Matches)

## Purpose
Meta progression gives players long-term goals without affecting competitive fairness.

### Possible forms of meta progression (none affect gameplay):
- Player profile level  
- Cosmetic unlocks  
- Titles / badges  
- Transformation visual variants  
- Character skins  
- Emotes or banners  
- Achievement-style unlocks  

Competitive integrity is maintained:  
**No gameplay advantages are unlocked through progression.**

---

# 🌀 Summary of Core Loop

1. **Enter match**
2. **Fight for neutral** using fast aerial-heavy movement
3. **Convert hits** into short combo chains
4. **Switch forms** constantly for mixups and routing
5. Enter **Ultimate Form** on last stock
6. **Engage in high-risk offstage play**
7. **KO opponents** and manage stocks
8. **Win the match** and loop back to the menu progression

This loop defines the heart of Project 01’s gameplay experience.

