---
tags: [roblox, deep-dive, engine-reference, atlas, concept, type/atlas, area/2d]
source: "LihFolk Vault V2 (CC BY 4.0), adapted"
---
# Tilemaps

> [!tldr] TL;DR
> - A tilemap stores a level as a few arrays of small numbers, which makes it cheap to save, cheap to collide against, cheap to...
> - Flatten the camera and you have to fake parallax yourself (see Tilemaps Cameras and Parallax for 2D Levels).
> - Tilemaps Cameras and Parallax for 2D Levels: load real levels from an editor, add the camera rules, add parallax.
> - Solidity. The server holds the tilemap (it is data, so this is cheap) and rejects positions inside solid tiles.

## In short

A tilemap stores a level as a few arrays of small numbers, which makes it cheap to save, cheap to collide against, cheap to send to the server, and easy to author in a dedicated editor. (from [[Tilemaps Cameras and Parallax for 2D Levels]])

## Key facts

- Flatten the camera and you have to fake parallax yourself (see Tilemaps Cameras and Parallax for 2D Levels). ([[Side-Scroller in 3D - Locking Camera and Movement to a Plane]])
- Tilemaps Cameras and Parallax for 2D Levels: load real levels from an editor, add the camera rules, add parallax. ([[2D Game Development Start Here]])
- Solidity. The server holds the tilemap (it is data, so this is cheap) and rejects positions inside solid tiles. ([[2D Multiplayer - Server Authority and Replicating GUI Worlds]])

## Mentioned in

10 notes in 2 sections. The 10 most relevant are linked:

### 51 2D Game Development
[[2D Collision Physics and Platformer Movement]] · [[2D Game Development Start Here]] · [[2D Multiplayer - Server Authority and Replicating GUI Worlds]] · [[A 2D Engine in a ScreenGui - Game Loop Entities and Rendering]] · [[Choosing GUI 2D or Locked-Camera 2.5D]] · [[EditableImage for Pixel Buffers and Procedural 2D]] · [[Pixel Art Pipeline - Aseprite to Roblox Without Blur]] · [[Side-Scroller in 3D - Locking Camera and Movement to a Plane]] · [[Tilemaps Cameras and Parallax for 2D Levels]]

### Root notes
[[Vault Map]]

