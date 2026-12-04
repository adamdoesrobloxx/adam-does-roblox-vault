---
tags: [roblox, deep-dive, engine-reference, atlas, api, type/atlas, area/vfx, area/ai, api/AudioDeviceInput]
source: "LihFolk Vault V2 (CC BY 4.0), adapted"
---
# AudioDeviceInput

> [!tldr] TL;DR
> - `AudioDeviceInput` has an access list: set `AccessType` to `Allow` and call `SetUserIdAccessList` with the user ids allowed to...
> - `AudioAnalyzer` exposes levels on the client, never audio data to keep, and its spectrum is empty when any input is an...
> - `AudioDeviceInput` represents a player's microphone (`Player`, `Muted`, `Active`, `Volume`, access lists).

## In short

`AudioDeviceInput` has an access list: set `AccessType` to `Allow` and call `SetUserIdAccessList` with the user ids allowed to hear. (from [[Voice Chat and Safety Features]])

API snapshot: class, inherits `Instance`.

## Key facts

- `AudioAnalyzer` exposes levels on the client, never audio data to keep, and its spectrum is empty when any input is an `AudioDeviceInput` (Roblox docs). ([[Voice Chat and Safety Features]])
- `AudioDeviceInput` represents a player's microphone (`Player`, `Muted`, `Active`, `Volume`, access lists). ([[The Audio API - Players Emitters Wires and Effects]])

## Mentioned in

3 notes in 3 sections. The 3 most relevant are linked:

### 07 Lighting VFX and Audio
[[The Audio API - Players Emitters Wires and Effects]]

### 15 AI Tools
[[AI Audio - Voice Music and SFX]]

### 26 Community and Moderation
[[Voice Chat and Safety Features]]

