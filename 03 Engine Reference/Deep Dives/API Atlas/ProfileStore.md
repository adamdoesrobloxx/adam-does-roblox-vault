---
tags: [roblox, deep-dive, engine-reference, atlas, concept, type/atlas, area/networking, area/data]
source: "LihFolk Vault V2 (CC BY 4.0), adapted"
---
# ProfileStore

> [!tldr] TL;DR
> - ProfileStore / profile library: A wrapper that adds session locking and safe saving on DataStores.
> - For whole player profiles, use a session lock (ProfileStore-style) so only one server owns the profile at a time.
> - Session locking (profile libraries such as ProfileStore): the destination waits until the source releases the lock.

## In short

ProfileStore / profile library: A wrapper that adds session locking and safe saving on DataStores. (from [[Glossary]])

## Key facts

- For whole player profiles, use a session lock (ProfileStore-style) so only one server owns the profile at a time. ([[AI Pitfalls - Data and Monetization]])
- Session locking (profile libraries such as ProfileStore): the destination waits until the source releases the lock. ([[Teleporting and Multi-Place Games]])

## Mentioned in

7 notes in 6 sections. The 7 most relevant are linked:

### 03 Architecture and Networking
[[Frameworks - Knit Matter and Others]] · [[Teleporting and Multi-Place Games]]

### 04 Data and Persistence
[[Session Locking and Profile Libraries]]

### 15 AI Tools
[[AI Pitfalls - Data and Monetization]]

### 28 Business and Careers
[[Open-Source Licenses for Roblox Libraries - Quick Reference]]

### 41 Multiplayer Services
[[Session State Across Places]]

### Root notes
[[Glossary]]

