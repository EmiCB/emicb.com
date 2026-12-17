---
layout: game-section

title: "Features by Version"
date: 2026-12-17

parent_game: "on-rails-shooter"
section_order: 0
section_summary: "summary"
build_version: "Current"

asset_root: "/assets/images/"
featured_image: "dust.jpg"
section_image: "dust.jpg"
itch_embed_id: 
itch_embed_width: 
itch_embed_height: 
---

## Upcoming Improvements / Considerations
- ObjectPooling for frequently used GameObjects (i.e. projectiles, hazards, targets) to avoid repeated instantiation and deletion
- Cohesive visual update after prototyping stage
- Comprehensive documentation on both custom editor tools and code
- Removal of .idea folder on GitHub because I forgot to add it to the .gitignore...

## v0.3.0 - Beta
- **Visual Overhaul** - replaced all placeholder assets with new themed ones
- **VFX** - added visual effects using Unity's particle system
- **Enemy Encounters** - configurable enemy encounters where flight path, formation, and entry time can be set
- **Multi-phase Boss Battle** - full boss battle to end the game
  - **Boss Weak Points** - areas to damage the boss that change during each phase

## v0.2.0 - Enemy Systems Prototype
- **Enemy System Refactor** - now uses `Enemy.cs` as a base class and Prefab variants to support multiple specialized enemy types
- **Scout Enemy** - moves side-to-side horizontally in player's path
- **Heavy Fighter Enemy** - tracks player position and moves toward them in the XY plane

## v0.1.0 - Combat Prototype
- **On-Rails Flight** - move horizontally and vertically within a bounding-box, scrolling environment
- **Movement Feedback and Maneuvers** - visual ship response to movement, left and right banking, and directional barrel rolls with horizontal momentum
- **Independent Targeting and Weapons System** - reticle controlled independently from ship movement, projectiles fire from weapon to reticle position converted to world-space, limited fire-rate
- **Gamepad Support** - choice of mouse and keyboard or gamepad controls
- **Collisions** - projectiles and player collide with hazards and targets
- **Health and Damage** - targets and player utilize reusable health component, allowing them to receive damage and enter a defeat state when their health reaches 0