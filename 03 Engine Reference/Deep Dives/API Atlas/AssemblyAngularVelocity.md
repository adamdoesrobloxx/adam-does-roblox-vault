---
tags: [roblox, deep-dive, engine-reference, atlas, api, type/atlas, area/studio, area/gameplay, api/AssemblyAngularVelocity]
source: "LihFolk Vault V2 (CC BY 4.0), adapted"
---
# AssemblyAngularVelocity

> [!tldr] TL;DR
> - `AssemblyAngularVelocity` is in world space, radians per second, which matches this function.
> - Setting `AssemblyLinearVelocity` and `AssemblyAngularVelocity` is supported on the assembly (Roblox docs, BasePart).
> - Filter with `Ctrl Shift P`: typing "velo" shows AssemblyLinearVelocity and AssemblyAngularVelocity (Docs).

## In short

`AssemblyAngularVelocity` is in world space, radians per second, which matches this function. (from [[Rotations Angles and Quaternions]])

API snapshot: member of `BasePart`.

## Key facts

- Setting `AssemblyLinearVelocity` and `AssemblyAngularVelocity` is supported on the assembly (Roblox docs, BasePart). ([[Centre of Mass, Anti-Flip and Self-Righting]])
- Filter with `Ctrl Shift P`: typing "velo" shows AssemblyLinearVelocity and AssemblyAngularVelocity (Docs). ([[Explorer Properties and Selection]])

## Mentioned in

7 notes in 7 sections. The 7 most relevant are linked:

### 01 Studio and Workflow
[[Explorer Properties and Selection]]

### 09 Gameplay Systems
[[Physics Assemblies and Constraints]]

### 15 AI Tools
[[AI Pitfalls - Stale APIs and Luau]]

### 22 Anti-Exploit and Security
[[Detecting Movement Exploits - Speed Fly Noclip Teleport]]

### 25 Physics and Vehicles
[[Centre of Mass, Anti-Flip and Self-Righting]]

### 40 Game Math
[[Rotations Angles and Quaternions]]

### 62 Engine Reference Cards
[[BasePart - Engine Reference Card]]

