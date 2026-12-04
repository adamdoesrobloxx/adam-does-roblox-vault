---
tags: [roblox, deep-dive, engine-reference, atlas, api, type/atlas, area/ui, area/platform, api/GetImageForKeyCode]
source: "LihFolk Vault V2 (CC BY 4.0), adapted"
---
# GetImageForKeyCode

> [!tldr] TL;DR
> - `GetImageForKeyCode` returns an image appropriate to the connected controller type, so PlayStation players see PlayStation...
> - PlayStation players see Xbox glyphs: Custom glyph sheet -> `GetImageForKeyCode` (Controller Support QoL)
> - Fallback for any system: `UserInputService:GetImageForKeyCode(keyCode)` gives platform-specific gamepad images, and...
> - Symptom: wrong glyphs on gamepad or other keyboard layouts; use `GetStringForKeyCode` or `GetImageForKeyCode`.

## In short

`GetImageForKeyCode` returns an image appropriate to the connected controller type, so PlayStation players see PlayStation glyphs (Roblox docs). (from [[Controller Support QoL]])

API snapshot: member of `UserInputService`.

## Key facts

- PlayStation players see Xbox glyphs: Custom glyph sheet -> `GetImageForKeyCode` ([[Controller Support QoL]])
- Fallback for any system: `UserInputService:GetImageForKeyCode(keyCode)` gives platform-specific gamepad images, and `GetStringForKeyCode` gives keyboard strings (Docs). ([[Input - UserInputService and ContextActionService]])
- Symptom: wrong glyphs on gamepad or other keyboard layouts; use `GetStringForKeyCode` or `GetImageForKeyCode`. ([[UserInputService - Engine Reference Card]])
- Button prompts match the device: `InputActionLabel` for Input Action System bindings, otherwise `UserInputService:GetStringForKeyCode()` or `GetImageForKeyCode()`. ([[Console and VR Release Checklists]])

## Mentioned in

6 notes in 4 sections. The 6 most relevant are linked:

### 05 UI and UX
[[Gamepad and Console UX]] · [[Input - UserInputService and ContextActionService]]

### 49 Roblox Platform Features
[[Console and VR Release Checklists]]

### 58 Player QoL and Game Tweaks
[[Controller Support QoL]] · [[Rebinding Controls with the Input Action System]]

### 62 Engine Reference Cards
[[UserInputService - Engine Reference Card]]

