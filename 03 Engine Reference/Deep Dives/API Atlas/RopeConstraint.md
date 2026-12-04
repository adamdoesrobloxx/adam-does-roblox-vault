---
tags: [roblox, deep-dive, engine-reference, atlas, api, type/atlas, area/physics, area/animation, api/RopeConstraint]
source: "LihFolk Vault V2 (CC BY 4.0), adapted"
---
# RopeConstraint

> [!tldr] TL;DR
> - `RopeConstraint` is not a rope: it is a maximum-distance limit between two attachments with a visual line drawn between them...
> - Avoid: Expecting RopeConstraint to collide or wrap -> Accept it, or visual verlet with collision.
> - RopeConstraint uses: restitution chosen, winch force above weight, explicit ownership.
> - `HingeConstraint`, `RopeConstraint` and friends work as normal; in GUI 2D each of these is a mini physics project.

## In short

`RopeConstraint` is not a rope: it is a maximum-distance limit between two attachments with a visual line drawn between them (from [[Ropes Chains and Soft Bodies]]).

API snapshot: class, inherits `Constraint`.

## Key facts

- Avoid: Expecting RopeConstraint to collide or wrap -> Accept it, or visual verlet with collision. ([[Ropes Chains and Soft Bodies]])
- RopeConstraint uses: restitution chosen, winch force above weight, explicit ownership. ([[Ropes Chains and Soft Bodies]])
- `HingeConstraint`, `RopeConstraint` and friends work as normal; in GUI 2D each of these is a mini physics project. ([[Choosing GUI 2D or Locked-Camera 2.5D]])

## Mentioned in

6 notes in 5 sections. The 6 most relevant are linked:

### 08 Animation
[[Scale and Animation]]

### 09 Gameplay Systems
[[Physics Assemblies and Constraints]]

### 25 Physics and Vehicles
[[Physics and Vehicles Start Here]] · [[Ropes Chains and Soft Bodies]]

### 46 Resource Library
[[Official Docs - Physics]]

### 51 2D Game Development
[[Choosing GUI 2D or Locked-Camera 2.5D]]

