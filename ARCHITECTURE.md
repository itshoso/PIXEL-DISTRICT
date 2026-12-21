# Architecture - PIXEL DISTRICT

## Overview
PIXEL DISTRICT is built using the Bevy engine (v0.20.1) in Rust. It follows a data-driven, ECS-centric architecture where game logic is separated into distinct modules for scalability.

## Modules
- `game`: Core game state, global configuration, and scene management.
- `player`: Movement, animation, interaction, and stats.
- `world`: Chunk-based tile management, generation, and collision.
- `items`: Inventory system, crafting logic, and item definitions.
- `npc`: AI behavior trees, dialogue systems, and schedules.
- `quests`: Quest objectives, rewards, and journal tracking.
- `economy`: Shop systems, player currency, and business management.
- `ui`: Menus, HUD, and inventory overlays.
- `save`: Serialization and persistence of game state.
- `audio`: Sound and music management.

## Tech Stack
- Language: Rust
- Engine: Bevy 0.20.1
- Serialization: Serde + RON
- Rendering: Bevy 2D
