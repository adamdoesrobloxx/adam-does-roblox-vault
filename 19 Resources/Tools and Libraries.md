---
tags: [roblox, resources, tools]
---
# Tools and Libraries

The open-source tools and Luau libraries Roblox devs use the most, what each one is for, and when you actually need it.

> [!info] Links, not copies
> These are links to each project's own GitHub page, so you always get the latest version. Each project has its own license (shown below). Read it before you ship.

## Tools (run on your computer)
| Tool | Link | What it does | License |
|---|---|---|---|
| **Rojo** | https://github.com/rojo-rbx/rojo | Keep your scripts as files on your computer and sync them into Studio. Lets you use VS Code, git and AI coding tools on real files. | MPL-2.0 |
| **Wally** | https://github.com/UpliftGames/wally | A package manager for Roblox. Install libraries with one command instead of copying models. | MPL-2.0 |
| **Luau LSP** | https://github.com/JohnnyMorganz/luau-lsp | Autocomplete, type checking and errors for Luau in VS Code. | MIT |
| **Selene** | https://github.com/Kampfkarren/selene | A linter. Finds bugs and bad patterns before you press Play. | MPL-2.0 |
| **StyLua** | https://github.com/JohnnyMorganz/StyLua | Auto-formats your Luau so every script looks the same. | MPL-2.0 |

> [!tip] Do you need these?
> No, not to start. Building straight in Studio with Claude connected through the Studio MCP is fine ([[Free Guide - Connect AI to Roblox Studio]]). Rojo + Luau LSP become worth it when your game has lots of scripts or more than one person works on it.

## Libraries (go inside your game)
| Library | Link | Use it for | License |
|---|---|---|---|
| **ProfileStore** | https://github.com/MadStudioRoblox/ProfileStore | Player data saving with session locking, so data doesn't get lost or duplicated. | Apache-2.0 |
| **Promise** | https://github.com/evaera/roblox-lua-promise | Cleaner code for things that take time (data loading, web requests, waits). | MIT |
| **RbxUtil** | https://github.com/Sleitnick/RbxUtil | A set of small helpers: Signal, Trove (cleanup), TableUtil and more. | MIT |
| **Fusion** | https://github.com/dphfox/Fusion | Build UI from code that updates itself when your data changes. | MIT |
| **Iris** | https://github.com/SirMallard/Iris | Quick debug windows and dev menus while you test. | MIT |
| **Cmdr** | https://github.com/evaera/Cmdr | A command console for admin and test commands (give coins, teleport, reset data). | MIT |
| **TopbarPlus** | https://github.com/1ForeverHD/TopbarPlus | Add your own buttons to the Roblox topbar. | see its repo |

## Rules for using any library
- **Install from the official repo** above (or Wally), never a random re-upload or a Toolbox copy.
- **Pin a version** and update on purpose. Read the changelog before updating.
- **One library per job.** Don't add a second data saver or UI framework on top of one you already have.
- **Tell Claude** which libraries your game uses in your `CLAUDE.md`, so it uses them instead of writing its own.
- Free models in the Toolbox are not libraries. They can hide scripts, so check everything inside them ([[Importing Assets into Roblox]]).

## Official Roblox sources
- **Creator Docs:** https://create.roblox.com/docs . The source of truth for every API. Download it for Claude: [[Give Claude the Official Docs]].
- **Luau language:** https://github.com/luau-lang/luau (MIT). The language itself, with its own docs at https://luau.org .

## Related
- [[Community GitHub Skills and Repos]]
- [[Community Resources]]
- [[Give Claude the Official Docs]]
- [[DataStoreService]]
- [[Free Guide - Connect AI to Roblox Studio]]
- [[Assets Index]]
