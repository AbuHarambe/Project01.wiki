# Project 01 — Phase 1 Production Roadmap (Prototype Build)
### MonkeyForge Studio

## Purpose
This roadmap defines all work required to complete the **Prototype / Vertical Slice** for Project 01.  
It covers:
- core mechanics  
- one character  
- two base forms + ultimate  
- one stage  
- basic UI  
- movement & combat foundation  

NO items, NO online multiplayer, NO cosmetics, NO full menus.

---

# 🗂 PHASE 1 — PROTOTYPE STRUCTURE

**Milestone 1 — Core Foundation**  
**Milestone 2 — Character Combat Systems**  
**Milestone 3 — Transformation + Ultimate System**  
**Milestone 4 — First Playable Character**  
**Milestone 5 — Prototype Stage + UI**  
**Milestone 6 — Prototype Polish + Debug Tools**  
**Milestone 7 — Playable Prototype Build**

Each milestone contains detailed task lists.

---

# 🎯 Milestone 1 — Core Foundation

## Goal  
Get the technical base and movement skeleton running.

## Tasks

### ✔ Project Setup
- Create folders following TOD structure  
- Implement DataLoader (JSON loader)  
- Set up globals (game settings, constants, input)

### ✔ Base Character Scene
- Create `CharacterBase.tscn`
- Add:
  - CharacterBody2D  
  - CollisionShape2D  
  - Hurtbox (Area2D)  
  - HitboxManager node  
  - AnimationPlayers (Movement / Attacks / Forms)  
  - StateController script  
  - FormController script  
  - AttackController script  

### ✔ Player Input System
- Register input actions (move, jump, dash, attack light/heavy, transform, ultimate toggle)  
- Implement InputBuffer  
- Implement AttackQueue  

### ✔ Movement Mechanics
- Left/right movement  
- Ground jump  
- Air jumps  
- Wall jump  
- Dash with freeze  
- Fast-fall  

### ✔ Debug Options (Optional if needed)
- Basic on/off hitbox debugging mode

---

# 🎯 Milestone 2 — Character Combat Systems

## Goal  
Implement the core combat loop with placeholder art.

## Tasks

### ✔ Hitbox System
- Pre-attached hitboxes  
- Hitbox enable/disable via animation events  
- Basic hit detection  
- Apply damage/knockback/DI  
- Apply fixed hitstun

### ✔ Hurtbox System
- Hurtbox scaling with animations  
- Clean rectangle/circle shapes  

### ✔ Attack Data System
- JSON structure for:
  - damage  
  - knockback  
  - knockback growth  
  - angle  
  - cancel rules  
  - form restrictions  
  - ultimate modifiers  

### ✔ Light Attacks (Placeholder)
- Light Neutral  
- Light Side  
- Light Down  
- Aerial versions (unique movement-based)

### ✔ Heavy Attacks
- Charge detection  
- Heavy cancel window  
- Heavy knockback scaling  

---

# 🎯 Milestone 3 — Transformation & Ultimate System

## Goal  
Implement all form mechanics.

## Tasks

### ✔ Form Switching
- Transform animation trigger (6–10 frames)  
- Cancel attacks on switch  
- Apply dash cooldown  
- Form restrictions:
  - no switching during hitstun  
  - no switching during knockback  
  - no switching on ledges  

### ✔ Form Data
- Load form-specific stats via JSON  
- Allow each form to have:
  - different attacks  
  - different animations  
  - different stats if desired  

### ✔ Ultimate Form Controller
- Ultimate meter  
  - drains while active  
  - pauses while inactive  
  - never refills  
- Toggle on/off  
- Apply multipliers (default 1.25×)  
- Load ultimate modifiers from JSON  

---

# 🎯 Milestone 4 — First Playable Character (Core Attacks)

## Goal  
Complete the full moveset for one prototype character.

## Tasks

### ✔ Base Form 1 Moveset
- Light Neutral  
- Light Side  
- Light Down  
- Aerials (unique movement-based)  
- Heavy Neutral  
- Heavy Side  
- Heavy Down  

### ✔ Base Form 2 Moveset
(Same structure as Base Form 1)

### ✔ Ultimate Form Moveset
- Modified or enhanced versions of base attacks  
- Slight range or strength increase  
- Same controls

### ✔ Finalize Cancel Rules
- Light → dash  
- Light → switch  
- Heavy charge → dash  
- Heavy charge → switch  

---

# 🎯 Milestone 5 — Stage + UI

## Goal  
Add a simple but complete stage and basic HUD.

## Tasks

### ✔ Prototype Stage
- Simple competitive layout  
- Clean platforms  
- Blast zones  
- Spawn points

### ✔ Camera System
- Player distance zoom  
- Stage clamps  
- No screenshake

### ✔ HUD Elements
- Damage %  
- Stocks  
- Form indicator  
- Ultimate meter  

### ✔ Debug UI (Optional)
- State name  
- Velocity  
- DI vector  
- Hitbox toggle  

---

# 🎯 Milestone 6 — Prototype Polish

## Goal  
Make the prototype smooth, testable, and fun.

## Tasks

### ✔ Polish Movement
- Tune jump heights  
- Tune dash freeze timing  
- Tune fast-fall multiplier  
- Tune aerial drift control  

### ✔ Polish Attacks
- Adjust hit angles  
- Adjust knockback  
- Adjust cancel windows  
- Tune aerial momentum shifts  

### ✔ Add Basic SFX
- attack  
- hit  
- jump  
- dash  
- transform  

### ✔ Placeholder Animations
- Basic silhouettes  
- Minimal smears  
- Clear telegraphing  

---

# 🎯 Milestone 7 — Prototype Build Release

## Goal  
A fully playable build of:

- 1 character with 2 forms + ultimate  
- full movement system  
- full combat system  
- full form mechanics  
- 1 stage  
- functional UI  

## Deliverables
- Executable build  
- Optional web export for easy sharing  
- Clear TODOs for Phase 2  
- Playtest-ready system  

---

# 🧩 End of Phase 1

At this point, Project 01 will have:
- a playable character  
- fully working forms  
- working combat  
- movement + DI + knockback  
- one stage  
- basic HUD  

This becomes the foundation for all future development.

