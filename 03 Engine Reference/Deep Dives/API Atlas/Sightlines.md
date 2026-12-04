---
tags: [roblox, deep-dive, engine-reference, atlas, concept, type/atlas, area/world, area/design]
source: "LihFolk Vault V2 (CC BY 4.0), adapted"
---
# Sightlines

> [!tldr] TL;DR
> - Sightlines are what the player actually sees from a spot; they also leak locked zones, the map edge and unfinished areas (from...
> - If your game supports portrait mode, horizontal view collapses to about a third and almost every lateral sightline breaks.
> - Sightline parity. Every long sightline should have a matching one.
> - Sightline length should match the roster: no 400-stud sightlines if there are no long-range weapons.

## In short

Sightlines are what the player actually sees from a spot; they also leak locked zones, the map edge and unfinished areas (from [[Level Design Principles - Flow Sightlines and Landmarks]]).

## Key facts

- If your game supports portrait mode, horizontal view collapses to about a third and almost every lateral sightline breaks. ([[Level Design Principles - Flow Sightlines and Landmarks]])
- Sightline parity. Every long sightline should have a matching one. ([[Combat Arena and Encounter Layout]])
- Sightline length should match the roster: no 400-stud sightlines if there are no long-range weapons. ([[Genre Playbook - Shooters FPS and TPS]])
- The objective is the landmark. Light it, colour it in team-neutral accents, and make it visible from each spawn exit (Level Design Principles - Flow Sightlines and Landmarks). ([[Objective Mode Maps - Capture the Flag, King of the Hill and Control Points]])

## Mentioned in

26 notes in 10 sections. The 25 most relevant are linked:

### 06 World Building and Art
[[Foliage Props and Scatter]] · [[Level Design for Roblox]] · [[Procedural World Generation]] · [[World Composition and Set Dressing - Designed, Not Scattered]] · [[Zone and Biome Art Direction]]

### 10 Game Design and Genres
[[Genre Playbook - Battle Royale]] · [[Genre Playbook - Shooters FPS and TPS]]

### 17 Pipelines
[[Environment and Level Pipeline]]

### 25 Physics and Vehicles
[[Vehicles and StreamingEnabled - Atomic Models and Streaming Ahead of the Driver]]

### 33 Level Design
[[Combat Arena and Encounter Layout]] · [[Kill Planes, Map Boundaries and Out-of-Bounds Recovery]] · [[Level Design Principles - Flow Sightlines and Landmarks]] · [[Level Design Start Here]] · [[Lobby and Hub Design]] · [[Objective Mode Maps - Capture the Flag, King of the Hill and Control Points]] · [[Playtest Heatmaps - Position and Death Maps]] · [[Spawn Points Safe Zones and Respawn Flow]] · [[Teaching Through Level Design]]

### 43 Genre Systems End to End
[[Horror Monster Chase AI End to End]]

### 51 2D Game Development
[[2D Game Development Start Here]] · [[Tilemaps Cameras and Parallax for 2D Levels]]

### 55 Modelling Nuance and Readability
[[Modelling to the Roblox Camera and Player Scale]]

### 60 High-Craft Game Teardowns
[[Teardown - Evade]] · [[What Craft Looks Like on Roblox - Lessons from Top Studios]]

### Root notes
[[Vault Map]]

Also mentioned in (not linked): Modelling Nuance Start Here

