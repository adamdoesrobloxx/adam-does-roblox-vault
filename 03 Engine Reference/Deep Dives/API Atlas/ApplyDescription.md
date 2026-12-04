---
tags: [roblox, deep-dive, engine-reference, atlas, api, type/atlas, area/ai, area/platform, api/ApplyDescription]
source: "LihFolk Vault V2 (CC BY 4.0), adapted"
---
# ApplyDescription

> [!tldr] TL;DR
> - `ApplyDescription` is a yielding server call that can fail (asset loading); wrap it in `pcall`, and apply only to a fully...
> - Avoid: `ApplyDescription` without pcall -> pcall, fallback look.
> - Wrong: `GetProductInfo`, `PlayerOwnsAsset`, `AwardBadge`, `LoadCharacter`, `IsInGroup`, `GetRankInGroup`, `ApplyDescription`...
> - Avoid: `GetProductInfo`, `PlayerOwnsAsset`, `LoadCharacter`, `IsInGroup`, `IsFriendsWith`, `ApplyDescription` -> the same name...

## In short

`ApplyDescription` is a yielding server call that can fail (asset loading); wrap it in `pcall`, and apply only to a fully loaded character (after `CharacterAppearanceLoaded` if you mix with the player's own avatar). (from [[Character Select and Class Systems with Different Rigs]])

API snapshot: member of `Humanoid`; flagged deprecated.

## Key facts

- Avoid: `ApplyDescription` without pcall -> pcall, fallback look. ([[Character Select and Class Systems with Different Rigs]])
- Wrong: `GetProductInfo`, `PlayerOwnsAsset`, `AwardBadge`, `LoadCharacter`, `IsInGroup`, `GetRankInGroup`, `ApplyDescription`, `ReserveServer`, `CreateHumanoidModelFromDescription`. ([[AI Pitfalls - Stale APIs and Luau]])
- Avoid: `GetProductInfo`, `PlayerOwnsAsset`, `LoadCharacter`, `IsInGroup`, `IsFriendsWith`, `ApplyDescription` -> the same name + `Async`. ([[API Renames and Deprecations 2025-2026]])

## Mentioned in

9 notes in 7 sections. The 9 most relevant are linked:

### 09 Gameplay Systems
[[Character Select and Class Systems with Different Rigs]]

### 15 AI Tools
[[AI Pitfalls - Stale APIs and Luau]] · [[What AI Models Get Wrong in Roblox]]

### 29 Luau Cookbook
[[Cookbook - Players and Characters]]

### 37 Avatars and UGC
[[HumanoidDescription and Outfit Systems]]

### 49 Roblox Platform Features
[[API Renames and Deprecations 2025-2026]] · [[Engine and API Changes 2025-2026]]

### 62 Engine Reference Cards
[[Humanoid - Engine Reference Card]]

### Root notes
Open Questions - Whole Vault

