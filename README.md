# D&D 5e AI Assistant (Local / Claude Code)

A rules-accurate D&D 5e assistant powered by Claude Code. All official 5e data is stored locally — no internet lookups needed during play.

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and authenticated with your own Anthropic/Claude account

## Setup

```bash
git clone https://github.com/amaurer1010/dnd-assistant.git
cd dnd-assistant
claude
```

That's it. The `CLAUDE.md` is auto-loaded and Claude becomes a rules-accurate D&D 5e expert.

## What's included

- **Full book text**: 2024 & 2014 PHB, 2024 & 2014 DMG
- **Spells**: 2024 PHB, 2014 PHB, Xanathar's, Tasha's
- **Classes**: All 12 core classes
- **Monsters**: Monster Manual bestiary
- **Everything else**: Races, backgrounds, feats, magic items, conditions, invocations, maneuvers

Claude searches these files directly rather than guessing — answers are sourced and accurate.

## Example prompts

- *"Help me create a Half-Elf Warlock with the Archfey patron"*
- *"How does Sneak Attack actually work?"*
- *"What's the difference between 2014 and 2024 Paladin smite?"*
- *"Look up Counterspell — full rules"*
- *"Walk me through a full combat turn for my Sorcerer"*

## Character sheets

Drop your character info in the `Characters/` folder. You can paste it into the chat or ask Claude to reference it.

## Data source

Rule data from the open-source [5etools](https://github.com/5etools-mirror-3/5etools-src) project.
