# Project 01 — Combat Design Bible
### MonkeyForge Studio

## Purpose of This Document
The Combat Design Bible (CDB) defines all mechanical systems that govern combat in Project 01.  
It establishes **movement**, **attacks**, **hit behavior**, **transformations**, **forms**, **items**, **defensive tools**, and **combo philosophy**.  
This document acts as the authoritative reference for every combat decision in development.

---

# 🕹 Movement System

## 1. Movement Speed Philosophy
Project 01 uses **mixed movement speeds** that vary based on:
- Character identity  
- Current form  
- Ultimate form state  

Some forms are faster or slower to support different playstyles.

---

## 2. Dash-Only Mobility
Characters do **not** have a walk/run distinction.  
Movement is built around:
- **Directional movement** (left/right)  
- **Dash** (primary speed tool)  

Dash provides:
- Quick bursts of mobility  
- Invincibility frames  
- Cancel windows for attacks  
- A freeze window for timing precision  

---

## 3. Aerial Movement Freedom
Aerial mobility is extremely freeform:
- **Very strong drift** in all forms
- **2 air jumps** by default (varies per character)
- **Dash with no directional input freezes mid-air briefly**
- **Form switching in the air also freezes movement briefly**

The game encourages aerial creativity and positioning control.

---

## 4. Jump System
Default rules:
- **1 ground jump**
- **2 air jumps**
- **Wall jumps (2 total jumps allowed after wall jump)**

Character variations:
- Additional jumps (light characters)  
- Fewer jumps (heavy characters)  
- Unique jumps (glide, hover, charge jump)  

---

## 5. Dash Rules
Dash behaves similarly to Brawlhalla:
- Dash direction follows movement input  
- Dash without input creates a brief mid-air freeze  
- Dash has invincibility frames  
- Dash serves as:
  - attack cancel tool  
  - movement boost  
  - defensive option  
  - escape tool  

Switching forms **activates dash cooldown**, preventing back-to-back evasion.

---

## 6. Fast-Fall
Fast-fall occurs when:
- **Holding Down** in mid-air

Rules:
- Multiplies gravity  
- Does not instantly set velocity  
- Cannot be toggled on/off rapidly  
- Can be used to escape combos or mix fall speeds  

---

# ⚔️ Attack System

## 7. Attack Types
Project 01 uses two categories of attacks:

### **Light Attacks**
- Fast  
- Core combo tools  
- Unique animations for ground and air  
- Cancelable via dash or switch  

### **Heavy Attacks**
- Chargeable  
- Kill options  
- Start slower, end with powerful knockback  
- Also cancelable, but only during early frames  

No “special moves” exist by default — special behaviors may appear on a per-character basis.

---

## 8. Aerial Attack Identity
Aerials are **unique**, not copies of ground attacks.

Design goals:
- Movement-based  
- Change player momentum  
- Enable route variety  
- Useful for crossups, positioning, or spike attempts  

Each aerial moves the player significantly:
- forward aerial = forward drift  
- back aerial = backwards push  
- down aerial = dive or pop  
- neutral aerial = controlled hover / stall options  

---

## 9. Hitstun System
Hitstun is:
- **Short**
- **NOT scaling with damage %**
- Exists mainly to create impact and prevent instant mashing
- Allows immediate DI influence

Combos emerge from:
- hit angles  
- movement control  
- reads  
- transformation mixups  

NOT long guaranteed stun sequences.

---

## 10. Knockback Behavior
Knockback follows a **Brawlhalla-like scaling**:
- Lower base knockback on most moves  
- Scaling knockback grows with opponent damage %  
- Encourages edgeguarding and aerial chases  

Knockback is a major kill mechanic.

---

## 11. Directional Influence (DI)
**Full DI** is included.

Players can modify:
- Knockback angle  
- Knockback distance  
- Aerial drift out of hitstun  

Keyboard DI is slightly less granular but still fully viable.

---

## 12. Attack Cancels
Moves can be canceled ONLY through:
- **Dash**  
- **Form Switch**

Cancel rules:
- Only **light attacks** and **chargeable heavy attacks** can be canceled  
- Cancels must occur during early/mid animations  
- Canceling heavy attacks is harder and more punishable  
- Canceling with switch applies dash cooldown  

This system rewards:
- precision  
- timing  
- transformation-based routing

---

## 13. Landing Lag
Aerial attacks incur **subtle landing lag** for readability and balance.

Landing lag:
- exists but is short  
- prevents nonstop aerial spam  
- varies slightly by attack and character  

---

# 🧬 Transformation System

## 14. Forms Overview
Each character has:
- **Base Form 1**  
- **Base Form 2**  
- **Ultimate Form** (triggered on last stock)

---

## 15. Transformation Animation
Switching forms has a **6–10 frame animation**:
- fast enough to use mid-combo  
- slow enough to be punishable  
- freezes the character briefly  
- creates high-skill technical options  

---

## 16. Switching Restrictions
Players CANNOT switch:
- during hitstun  
- during knockback  
- during edge-hang  
- during transformation animation  
- during dash i-frames  

Players CAN switch:
- on ground  
- in air  
- after attacks  
- during neutral  
- during recoveries (if safe)  

Switching:
- cancels current attack  
- triggers dash cooldown  

---

## 17. Ultimate Form System
Ultimate Form activates via **its own button** when the player is on their last stock.

### Ultimate Form Bar:
- Drains only while in ultimate form  
- Pauses when switching to base forms  
- **Never refills** in a match  
- Forces strategic use  

### Ultimate Form Power Level:
- **Default = 25% stronger**  
- Range, effects, speed, and properties may vary by character  
- Some transformations might gain:
  - extra projectiles  
  - enhanced movement  
  - unique heavy attacks  
  - modified aerials  

Ultimate form is a **comeback mechanic**, not a win button.

---

# 🧱 Hitboxes & Hurtboxes

## 18. Hitbox Style
Hitboxes are:
- **Clean geometric shapes** (circles/rectangles)
- Consistent across all characters  
- Easy to read and debug  

No hand-drawn distorted hitboxes.

---

## 19. Hurtbox Behavior
Hurtboxes:
- **Squash and stretch** with character animations  
- Expand during big attacks  
- Shrink during certain mobility moves  
- Maintain readability at all times  

The goal is competitive fairness with stylized motion.

---

# 🎁 Items

## 20. Item Spawn Rules
- Items spawn every **X seconds** (default: ~90)  
- Spawns are **announced** visually/aurally  
- The item type is random  
- Items appear at set spawn points  

This adds tactical moments without overwhelming neutral.

---

## 21. Item Pickup System
- Items require a **pickup button**  
- Holding an item restricts the player to **light attacks only**  
- Heavy attacks **throw** the item  
- The pickup button also throws items  

Items:
- **Bomb** (explodes on first collision, no bounce)  
- **Knockback Ball** (strong projectile)  
- **Mine** (sticks on first non-player collision, detonates on hit)  

---

# 🛡 Defensive Mechanics

## 22. Dodges = Dashes
There are no separate dodges or rolls.

Dash contains:
- Invincibility frames  
- High mobility  
- Directional control  
- Cancel options  
- Mid-air freeze when not given direction  

Dash is the only defensive mechanic available to all characters.

---

## 23. Shields / Parry
Default rules:
- **No shield**  
- **No global parry mechanic**  

Character-specific parries or defensive stances MAY exist later.

---

# 🔗 Combo Philosophy

## 24. Combo Gravity
Gravity is **normal** during combos.

No additional:
- victim gravity scaling  
- attacker gravity scaling  
- anti-infinite system beyond physics and DI  

Combos rely on:
- hit angles  
- movement tech  
- transformation synergy  
- player reads  

---

## 25. Stale Moves
No stale-move diminishing return system.

Anti-spam is handled through:
- the **input queue**  
- cancel window limitations  
- landing lag  
- spacing and timing penalties  

---

# 🌀 Summary

Project 01’s combat is built on:
- fast-paced aerial mobility  
- transformation-driven depth  
- clean animation & hitbox clarity  
- responsive controls  
- punishable but powerful cancels  
- high-risk offstage play  
- a unique ultimate form resource  
- freeform combo creativity  

The systems in this document define the **identity, feel, and competitive integrity** of MonkeyForge’s platform fighter.

