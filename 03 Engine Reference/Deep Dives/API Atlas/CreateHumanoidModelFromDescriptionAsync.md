---
tags: [roblox, deep-dive, engine-reference, atlas, api, type/atlas, area/animation, area/gameplay, api/CreateHumanoidModelFromDescriptionAsync]
source: "LihFolk Vault V2 (CC BY 4.0), adapted"
---
# CreateHumanoidModelFromDescriptionAsync

> [!tldr] TL;DR
> - `CreateHumanoidModelFromDescriptionAsync` builds a whole character Model, which is a web-backed, yielding operation.
> - `Players:CreateHumanoidModelFromDescriptionAsync(desc, Enum.HumanoidRigType.R15)` builds test dummies in Edit.
> - `Players:CreateHumanoidModelFromDescriptionAsync` in Edit returned a rig without Motor6Ds; build test rigs from rig attachments.

## In short

`CreateHumanoidModelFromDescriptionAsync` builds a whole character Model, which is a web-backed, yielding operation. (from [[HumanoidDescription and Outfit Systems]])

API snapshot: member of `Players`.

## Key facts

- `Players:CreateHumanoidModelFromDescriptionAsync(desc, Enum.HumanoidRigType.R15)` builds test dummies in Edit. ([[Custom Characters and StarterCharacter]])
- `Players:CreateHumanoidModelFromDescriptionAsync` in Edit returned a rig without Motor6Ds; build test rigs from rig attachments. ([[How the Animator Really Behaves]])

## Mentioned in

11 notes in 5 sections. The 11 most relevant are linked:

### 08 Animation
[[Animation Editor Workflow]] · [[Animator Deep Dive]] · [[Custom Characters and StarterCharacter]] · [[Engine Gotchas]] · [[How the Animator Really Behaves]] · [[R15 Rig Anatomy and Attachments]] · [[Testing Animations in Studio]]

### 09 Gameplay Systems
[[Characters and Humanoids]]

### 37 Avatars and UGC
[[HumanoidDescription and Outfit Systems]]

### 49 Roblox Platform Features
[[API Renames and Deprecations 2025-2026]]

### 62 Engine Reference Cards
[[Players - Engine Reference Card]]

