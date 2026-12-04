---
tags: [roblox, deep-dive, engine-reference, atlas, api, type/atlas, area/world, area/vfx, api/SurfaceLight]
source: "LihFolk Vault V2 (CC BY 4.0), adapted"
---
# SurfaceLight

> [!tldr] TL;DR
> - SurfaceLight needs a `BasePart` face. (from Light Sources and Shadows)
> - Give the glow module Neon, and add real lights (a SurfaceLight per window, or one PointLight inside) if the light should spill...
> - Local lights: PointLight, SpotLight and SurfaceLight.
> - In Roblox, emission does not light the world: give the glow module Neon, and add real lights, a SurfaceLight per window or one...

## In short

SurfaceLight needs a `BasePart` face. (from [[Light Sources and Shadows]])

API snapshot: class, inherits `Light`.

## Key facts

- Give the glow module Neon, and add real lights (a SurfaceLight per window, or one PointLight inside) if the light should spill onto snow or ground. ([[House Construction Method - Modular Kit Workflow]])
- Local lights: PointLight, SpotLight and SurfaceLight. ([[Lighting Untextured Art in Roblox]])
- In Roblox, emission does not light the world: give the glow module Neon, and add real lights, a SurfaceLight per window or one PointLight inside, if the snow in front should glow (Lighting Technologies and Settings). ([[Stylised Log Cabin Worked Example]])

## Mentioned in

6 notes in 6 sections. The 6 most relevant are linked:

### 06 World Building and Art
[[House Construction Method - Modular Kit Workflow]]

### 07 Lighting VFX and Audio
[[Light Sources and Shadows]]

### 13 Production and Case Studies
[[Planning and Scoping a Roblox Game]]

### 45 Procedural Blender Assets
[[Stylised Log Cabin Worked Example]]

### 46 Resource Library
[[Official Docs - Building and World]]

### 54 Untextured Stylised Modelling
[[Lighting Untextured Art in Roblox]]

