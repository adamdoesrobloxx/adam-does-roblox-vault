---
tags: [roblox, resources, ai-workflow, skills]
---
# Community GitHub Skills and Repos

Open-source Claude skills, MCP servers and starter projects for Roblox, from GitHub and the dev Discords. All of them have an open license (checked 2026-11-18).

> [!info] Links, not copies
> Install from each project's own GitHub page so you get the latest version and the real license file.

## Start here: Roblox's official plugin for Claude
| Repo | Link | What it does | License |
|---|---|---|---|
| **Roblox Studio (official)** | https://github.com/Roblox/roblox-studio-agent-plugin | Roblox's own plugin for AI assistants. In Claude Code run `/plugin`, search **Roblox Studio** and install it (Claude desktop: Customize > Plugins). Then ask "get me set up with Roblox Studio" and it walks you through the rest. | MIT |

This is now the easiest way to connect Claude to Studio ([[Connect Claude to Roblox Studio]]). The older official `studio-rust-mcp-server` repo is archived, so use the plugin instead.

## Claude skills for Roblox
| Repo | Link | What it does | License |
|---|---|---|---|
| **roblox-dev-skill** | https://github.com/MSayib/roblox-dev-skill | One skill that makes your agent a Roblox expert: Luau, architecture, common mistakes. | MIT |
| **roblox-skills (34 skills)** | https://github.com/AshExplained/roblox-skills | Skills for ideas, Luau architecture, gameplay systems and more. | MIT |
| **roblox-suite** | https://github.com/nonlooped/roblox-suite | A skill set focused on modern, non-deprecated Luau. | MIT |
| **ro-engineer** | https://github.com/excaldev/ro-engineer | Specialised skills for Roblox engineering tasks. | MIT |
| **roblox-agent-skills** | https://github.com/afrxo/roblox-agent-skills | Small set of Agent Skills for Roblox dev. | MIT |
| **animate-roblox-characters** | https://github.com/dillydog580/animate-roblox-characters | R6/R15 animations made with Blender through Claude. | MIT |
| **roblox-brain** | https://github.com/tabooharmony/roblox-brain | A skill library of Roblox Studio knowledge for coding agents. Fills the gaps Claude has about the engine. | MIT |
| **roblox-skills** | https://github.com/el4cteo/roblox-skills | An open list of Roblox skills for AI agents, many skills in one repo. | MIT |
| **vfxskill** | https://github.com/adnvli/vfxskill | A skill for polished VFX: particles, beams, trails and tweened effects. | MIT |
| **Stud UI Clean** | https://github.com/TemporaryLooker22/Stud-UI-Clean-Roblox | A skill + tested Luau kit for chunky stud-style simulator UI. | MIT |

## Studio connection
| Repo | Link | What it does | License |
|---|---|---|---|
| **robloxstudio-mcp** | https://github.com/Chrrxs/robloxstudio-mcp | A community MCP server for Studio: playtest control, screenshots, input, multiplayer testing and runtime debugging. | MIT |

Start with the official plugin above. Try the community server if you need extra playtest control or screenshots. Docs for the built-in Studio MCP: https://create.roblox.com/docs/studio/mcp

## Bigger toolkits
| Repo | Link | What it does | License |
|---|---|---|---|
| **awesome-gamedev-agent-skills** | https://github.com/gamedev-skills/awesome-gamedev-agent-skills | 79 game-dev skills (design, art, audio, testing) for many engines, Roblox included. | Apache-2.0 |
| **blender-skills** | https://github.com/EL4CTEO/blender-skills | Blender workflows as skills, for making models and rigs with Claude ([[Connect Claude to Blender]]). | MIT |
| **Roqer** | https://github.com/S4US/Roqer | An open-source AI agent that builds, scripts and playtests in Studio. | AGPL-3.0 |

More Luau modules (data, networking, combat, UI) are in [[Open Source Modules and Libraries]].

## Starter projects and modules
| Repo | Link | What it does | License |
|---|---|---|---|
| **roblox-game-boilerplate** | https://github.com/frrazer/roblox-game-boilerplate | A clean project layout made for AI agents: Rojo, Wally, typed networking, ProfileStore data, strict Luau. Good if you want a real file-based setup. | Unlicense (public domain) |
| **ViewportStencil** | https://github.com/sebasvcx/ViewportStencil | Show models "inside" surfaces with ViewportFrames: ground cracks, holes, portals, without cutting parts. | MIT |
| **Rokit** | https://github.com/rojo-rbx/rokit | Installs and pins versions of Rojo, Wally, StyLua and the rest. | MIT |

## Keep skills safe
| Repo | Link | What it does | License |
|---|---|---|---|
| **SkillSpector** | https://github.com/nvidia/skillspector | Scans third-party AI skills for malicious patterns, prompt injection and risky commands before you install them. | Apache-2.0 |

> [!warning] Skills run with your permissions
> A skill can tell Claude to run commands on your computer. Only install skills from a repo you can read, read the `SKILL.md` first, and scan anything from a zip someone posted in Discord.

> [!danger] Fake "MCP" and "skill" repos
> GitHub search is full of new repos with names like "Best Roblox Studio MCP Server 2026" or "Roblox Profile Tracker 2026": no license, a few weeks old, stars that appeared overnight, and a download button for an .exe or zip. Those are malware. Stick to the repos listed here, or ones that have a real license, a long commit history and code you can read.

## How to add one to your project
1. Open the repo and read the README + license.
2. Tell Claude: "install the skill from <repo link> into this project" (or clone it into your `.claude/skills` folder).
3. Add one line to your `CLAUDE.md` saying the skill exists and when to use it ([[CLAUDE.md Starter]]).
4. Test it on a copy of your place first.

## Related
- [[Community Resources]]
- [[Tools and Libraries]]
- [[Connect Claude to Roblox Studio]]
- [[CLAUDE.md Starter]]
