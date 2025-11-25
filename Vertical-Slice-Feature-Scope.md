# Project 01 — Prototype Feature List (Vertical Slice)
### MonkeyForge Studio

## Purpose
This document lists all features included in the **Prototype / Vertical Slice** of Project 01.  
This version is intended to:
- test core movement  
- test combat feel  
- validate transformation mechanics  
- establish the game's technical foundation  

Items, online play, multiple stages, and non-essential systems are excluded.

---

# 🎮 Core Gameplay Features

## 1. Movement System
- Left/right movement
- 1 ground jump + 2 air jumps
- Wall jump (consumes an air jump)
- Dash with:
  - directional input  
  - invincibility frames  
  - mid-air freeze if no direction given  
  - cancel properties
- Fast-fall by holding Down (gravity multiplier)

---

## 2. Combat System
- Light Attacks:
  - Light Neutral
  - Light Side
  - Light Down
  - Aerial Light Attacks (unique animations)
- Heavy Attacks:
  - Chargeable
  - Cancelable early via dash or switch
- Attack Cancel Rules:
  - Only light & chargeable heavies can be canceled
  - Cancel into dash or form switch
- Knockback System:
  - Brawlhalla-style knockback scaling
  - Fixed hitstun per move
  - Full DI (directional influence)
- Landing Lag:
  - Subtle, tuned per attack
- No specials or projectiles in prototype

---

## 3. Damage & Stocks
- Damage % UI
- Knockback scaling based on %  
- Default stock system  
- KO when leaving blast zones

---

# 🧬 Transformation System

## 4. Form System
- Base Form 1
- Base Form 2
- Mid-air transforming allowed
- 6–10 frame transform animation
- Transform cancels attacks
- Transform triggers dash cooldown
- Restrictions:
  - no switching during hitstun  
  - no switching during knockback  
  - no switching on ledges  

---

## 5. Ultimate Form System
- Activates only on last stock
- Toggle button: on/off
- Ultimate Meter:
  - drains while active  
  - pauses while inactive  
  - never refills  
- Default 1.25× damage/knockback
- Unique animations or slight visual changes

---

# 🎭 Prototype Character

## 6. One Fully Implemented Character
- Two base forms
- One ultimate form
- Unique attack sets per form
- Unique animations per form
- JSON-driven attack data

---

# 🗺 Stage & Camera

## 7. Single Prototype Stage
- Simple competitive layout  
- Clean platforms  
- Blast zones  
- Player spawn points  
- No hazards  
- No dynamic elements  

Camera:
- Stage clamped  
- Zooms based on player distance  
- No screenshake  

---

# 🎨 Visual & Audio

## 8. Art Direction
- 32×32 pixel characters  
- Clean flat colors  
- Thin outlines  
- No shading  
- Hand-drawn smears  
- Moderate impact frames  
- Pixel-only VFX

---

## 9. Sound
- Basic SFX for:
  - attacks  
  - hits  
  - jump  
  - dash  
  - transform  
- Simple BGM loop placeholder

---

# 🖥 UI / HUD

## 10. HUD Elements
- Damage %  
- Stock icons  
- Form indicator  
- Ultimate meter  
- Simple match timer (optional)

---

# ⚙ Technical Features

## 11. Systems Included
- JSON data loading (attacks/forms)
- Script-only state machine
- Modular hitbox manager
- Hurtbox scaling
- Input buffer + attack queue
- Animation events controlling hitboxes
- Debug overlays (hitboxes, DI vectors)

## 12. Systems Excluded from Prototype
- Items
- Online multiplayer
- Multiple characters
- Multiple stages
- Cosmetic system
- Training mode
- Menus beyond basic match start

---

# ✔ Prototype Goal
Deliver a **fully playable 1v1 combat sandbox** featuring:
- one character  
- two base forms  
- ultimate form  
- full combat system  
- one stage  
