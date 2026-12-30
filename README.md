# THE RECKLESS ELEMENTS

**Independent creative studio for original games and worlds.**

> **Latest Studio Workshop release: 2026-12-29 Plus**
>
> **Every RECKLESS ELEMENTS STUDIO project must use the latest verified Studio Workshop release and asset catalogs, and the latest verified versions of all Studio tools it uses.** Follow each project’s version pins, permissions, and approved upgrade process. [Studio-wide tooling policy](#studio-wide-tool-and-asset-catalog-policy)

THE RECKLESS ELEMENTS is a solo-led studio founded by J. A. Wood, developing original games and entertainment IP through narrative design, worldbuilding, visual development and publications.

## Active Game Development

### FATDOG
An original game in active Unity development. FATDOG retains the studio’s main production slot through creator-accepted Beta readiness.

### Gulf to Bay Bait and Tackle Simulator
In development and early production.

### Project Seraphin Machina
In development and early production. An original science-fiction and survival-action IP supported by worldbuilding, campaign design and visual development.

## Completed Publication

### Spellubeld & The Blue Between — Master Screen Edition
A completed 35-page digital publication introducing a surreal fantasy exploration world. The original property continues in development.

## Selected Original Worlds

### THE RECKLESS
The studio's flagship dark-fantasy IP, developed through narrative, characters, Monstra, visual worldbuilding, cartography, publications and interactive design.

## Development Practice

[Game finishing, optimization and polish workshop](docs/studio/GAME_FINISHING_OPTIMIZATION_AND_POLISH.md) · [Download the Word master](https://raw.githubusercontent.com/therecklesselements/therecklesselements/main/docs/studio/Game%20Finishing%20Optimization%20and%20Polish.docx)

**Studio development philosophy:** [HYPEROP — Master Development Philosophy v1.2](docs/development/hyperop/HYPEROP_MASTER_DEVELOPMENT_PHILOSOPHY_v1.2.md). HYPEROP is the studio's experience-first methodology for game design, production, content, interface, and technical development.

**Approved game-production method:** [AIARE LEGO-to-Chisel Production Doctrine v2.0](docs/development/hyperop/AIARE_LEGO_TO_CHISEL_PRODUCTION_DOCTRINE_v2.0.md). This companion method governs vision-led chassis discovery, macro assembly, playable proof, and original-IP refinement.

**Published technical documentation:** [AIARE — AI-Assisted Reverse Engineering Research Harness v1.0.0](docs/engineering/aiare/README.md). AIARE is a supporting research and verification methodology; the harness is a specification and test package, and local Codex/REA/Ghidra deployment remains unverified.

This GitHub is the studio’s home for selected development work. Documentation, technical examples and project materials will be shared as they become ready for public review. Production source, internal manuscripts and proprietary assets remain private.

Beyond its publicly presented work, THE RECKLESS ELEMENTS maintains a private development slate of additional original game and entertainment concepts. Projects are advanced selectively based on feasibility, creative value and production readiness.

### Studio-wide tool and asset catalog policy

Every RECKLESS ELEMENTS project uses the Studio Workshop tool catalog and approved asset catalogs for planning, production, and review. Start each task with the latest verified Studio Workshop release and current catalog editions. Check the official release or approved Studio source when version freshness matters. Studio Workshop 2026-12-29 Plus is the verified asset catalog baseline at the time of this update. Use a newer verified edition as soon as it is available.

Make full use of the approved capabilities relevant to the task, including source retrieval, native engine tools, design and asset discovery, automation, and verification. For game design, art, gameplay, animation, audio, UI, production tools, and asset purchases, search the current Workshop catalog, the project's existing assets, and authorized local and shared libraries before choosing a tool, creating a replacement, or recommending a purchase. Verify access, licensing, and the exact edition separately from a catalog listing.

Use the newest verified tool version compatible with the project's runbook and pinned dependencies. Treat any change to a project pin as a controlled upgrade under that project's approval and verification rules. Follow project permissions, privacy, and spending limits and the Studio production order.

#### Quick start for development chats

**What HYPEROP means**

When the creator says **“make this HYPEROP,”** that one word invokes the complete RECKLESS ELEMENTS Studio development method for the receiving project. Follow the workflow as set out in the Studio resources, from defining the intended experience and retrieving evidence through planning, implementation, verification, and handoff.

Account for the full Studio toolkit, including every available tool, skill, asset catalog, approved source, and proven workflow. Put each capability that can improve the result to work. If a capability is inapplicable or blocked, make that decision explicit during preflight or at the normal checkpoint. Apply the receiving project's version pins, permissions, model rules, production gates, and approval requirements throughout.

Use the latest verified Studio Workshop Brother Edition across design, art, gameplay, animation, audio, UI, and production. Search the catalog before choosing a tool, creating a replacement, or buying an asset. Use the relevant workflows, publisher guides, exact files, and recorded checks. Verify access, licensing, and compatibility, then record what you reused and verified at the project checkpoint. Follow the project's existing pins and permissions.

Run this from the Studio workspace root. From another project folder, resolve the launcher path against the registered Studio workspace root.

```powershell
node "Studio operations/Tooling/studio-tools.cjs" assets-catalog "describe the task or asset you need"
```

The launcher reads the installed Workshop profile at `$CODEX_HOME/studio-workshop-assets/locations.json` (normally `~/.codex/studio-workshop-assets/locations.json`). The parent folder of its `database` setting is the full local path to the active `Catalog` folder. The installer updates that path when you upgrade.

## Founder

**J. A. Wood — Founder & Creative Director**

Creative development informed by professional experience in SaaS support, training, quality assurance, documentation and operations.

© THE RECKLESS ELEMENTS / J. A. Wood. All rights reserved.
