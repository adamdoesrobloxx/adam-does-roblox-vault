---
tags: [roblox, deep-dive, engine-reference, atlas, api, type/atlas, area/ui, api/TopbarInset]
source: "LihFolk Vault V2 (CC BY 4.0), adapted"
---
# TopbarInset

> [!tldr] TL;DR
> - `TopbarInset` changes at runtime: Docs list health changes, `SetCoreGuiEnabled` calls and changes to Roblox controls, and...
> - Avoid: Reading `TopbarInset` once at startup.
> - HUD layout respects `TopbarInset` or `ScreenInsets`.

## In short

`TopbarInset` changes at runtime: Docs list health changes, `SetCoreGuiEnabled` calls and changes to Roblox controls, and recommend listening with `GetPropertyChangedSignal`. (from [[Safe Areas and Insets]])

API snapshot: member of `GuiService`.

## Key facts

- Avoid: Reading `TopbarInset` once at startup. ([[Safe Areas and Insets]])
- HUD layout respects `TopbarInset` or `ScreenInsets`. ([[GuiService - Engine Reference Card]])

## Mentioned in

3 notes in 3 sections. The 3 most relevant are linked:

### 05 UI and UX
[[Safe Areas and Insets]]

### 56 Field Notes
[[Centre-Screen Announcements That Stay Centred]]

### 62 Engine Reference Cards
[[GuiService - Engine Reference Card]]

