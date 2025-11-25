# Project 01 — Technical Overview Document (TOD)
### MonkeyForge Studio

## Purpose of This Document
This document defines the **technical architecture** of Project 01 in Godot 4.5.  
It describes the project structure, scene hierarchy, core systems, data formats, and tools used to implement the combat and gameplay design.

This is the reference for how the game is built under the hood.

---

# 🧩 Engine & Runtime

- **Engine**: Godot 4.5 (2D focus)
- **Physics Tick Rate**: 60 FPS (default)
- **Target Platform**: PC initially (keyboard/controller)
- **Networking**:  
  - Phase 1: Offline / local only  
  - TOD is written with future online support in mind, but no rollback/netcode implementation in the first milestone.

---

# 📁 Project Structure

Proposed top-level folder layout:

- `res://src/`
  - `core/` (singletons, utilities)
  - `player/` (base player, character variants, state scripts)
  - `combat/` (hitboxes, hurtboxes, attack logic)
  - `forms/` (form & transformation logic)
  - `items/` (base item + item types)
  - `stages/` (stage scenes & components)
  - `ui/` (menus, HUD, overlays)
  - `systems/` (camera, match manager, item spawner)
  - `tools/` (editor tools, debug helpers)
- `res://data/`
  - `attacks/` (JSON attack definitions)
  - `characters/` (JSON character/form configs)
  - `items/` (JSON item data)
  - `stages/` (JSON stage metadata)
- `res://art/`
  - `characters/`
  - `effects/`
  - `ui/`
  - `stages/`
- `res://audio/`
  - `sfx/`
  - `music/`
- `res://shaders/` (if needed later)

---

# 👤 Player Architecture

## 1. Base Character Scene

There is a **Base Character Scene** that all characters inherit from.

Path example:  
`res://src/player/CharacterBase.tscn`

### Node Hierarchy (example)

- `CharacterBase` (CharacterBody2D)
  - `SpriteRoot` (Node2D)
    - `Sprite` (AnimatedSprite2D or Sprite2D with AnimationPlayer)
  - `CollisionShape2D` (for physics)
  - `Hurtbox` (Area2D + CollisionShape2D)
  - `HitboxManager` (Node2D)
    - (Child hitbox nodes or spawned hitboxes)
  - `AnimationPlayer_Movement`
  - `AnimationPlayer_Attacks`
  - `AnimationPlayer_Forms`
  - `StateController` (Node or script-only state manager)
  - `FormController` (Node or script-only)
  - `AttackController`
  - `UltimateController`
  - `AudioEmitter` (for character SFX hooks)

Inherited character scenes:

- `Character_SwordMage.tscn` → inherits `CharacterBase.tscn`
- `Character_HeavyBrute.tscn` → inherits `CharacterBase.tscn`
- etc.

Each inherited scene:
- assigns different sprites/animations  
- links to different JSON attack data  
- defines form-specific settings.

---

## 2. State Machine

State system uses a **script-only state machine**:

- `StateController.gd` attached to `CharacterBase`
- Uses an `enum` or string state IDs:
  - `IDLE`, `RUN`, `JUMP`, `FALL`, `DASH`, `ATTACK`, `HITSTUN`, `TRANSFORM`, `RECOVERY`, etc.
- Each state handled by functions:
  - `_enter_state(state)`
  - `_exit_state(state)`
  - `_update_state(state, delta)`
  - `_physics_state(state, delta)`

No separate state nodes. Logic is centralized but organized by functions and `match` statements.

---

## 3. Animation System

Multiple `AnimationPlayer`s are used for clarity and modularity:

- `AnimationPlayer_Movement`  
  - idle, run, jump, fall, land, wall slide, dash start/end, etc.
- `AnimationPlayer_Attacks`
  - all light/heavy ground and aerial attacks
  - uses call methods/signals for:
    - enabling/disabling hitboxes
    - triggering sound effects
    - notifying cancel windows
- `AnimationPlayer_Forms`
  - form switching animations
  - ultimate transform / revert animations

Animation events (via call method tracks):
- `on_attack_hitbox_enable(attack_id)`
- `on_attack_hitbox_disable()`
- `on_attack_can_cancel()`
- `on_attack_finished()`
- `on_form_switch_start()`
- `on_form_switch_end()`

---

# 💥 Combat Implementation

## 1. Hitboxes

Hitboxes use a **hybrid approach**:

- Default: **pre-attached hitboxes** as child `Area2D` nodes:
  - e.g. `Hitbox_LightSide`, `Hitbox_HeavyDown`, etc.
  - Enabled/disabled by `HitboxManager` when attacks are active.
- Optional: Ability to **spawn dynamic hitboxes** (for projectiles, special cases).

`HitboxManager.gd`:
- Keeps references to all hitbox nodes.
- Receives commands from `AttackController` & animations.
- Controls:
  - which hitbox is active
  - hitbox metadata (damage, knockback, angle from JSON)
  - ownership (which player)

---

## 2. Hurtboxes

Hurtbox is a single `Area2D` with `CollisionShape2D` that:
- Squash/stretch with animation (via scale / shape size).
- May be temporarily shrunk during evasive motions (e.g. dashes).

Default implementation:
- 1 main hurtbox per character.
- Optional smaller additional hurtboxes for specific moves (later).

---

## 3. Attack Data

Attack data is stored as **JSON** under `res://data/attacks/`.

Example JSON structure (conceptual):

```json
{
  "attack_id": "sword_light_side_ground",
  "damage": 8,
  "knockback": 1.0,
  "knockback_growth": 1.2,
  "base_angle_deg": 30,
  "hitstun_frames": 8,
  "can_cancel_into": ["dash", "switch"],
  "form_restriction": "base_form_1",
  "ultimate_modifier": {
    "damage_multiplier": 1.25,
    "knockback_multiplier": 1.25
  }
}
