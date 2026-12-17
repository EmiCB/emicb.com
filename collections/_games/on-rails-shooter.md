---
layout: game

title: "On-Rails Underwater Shooter - Beta"
date: 2026-12-16
date_range: "December 2026"
category: coursework
course: "GSD 551"
status: in-development
page_complete: false

asset_root: "/assets/images/games/on-rails/"
featured_image: "underwater.png"
itch_embed_id: 21516827
itch_embed_width: 1280
itch_embed_height: 720
videos:
gallery:

# Technical Tags
tags:
- Unity
- C#
- Rider
- Web

# Team Info
team_type: "solo"
my_role: "Programmer"

links:
- name: "Play on itch.io"
  url: "https://emicb.itch.io/on-rails-space-shooter"
  icon:
- name: "View source on GitHub"
  url: "https://github.com/EmiCB/GSD-551-On-Rails-Shooter"
  icon:
---

On-rails style shooter for my GSD 551 course.

<!--more-->

The current version of this game is a combat prototype following in-class lectures. The description will be updated as it is developed into a polished game with custom visual identity and features.

## How to Play
<details class="design-documentation" open>
<summary>Mouse + Keyboard</summary>
<div markdown="1">
- `W`, `A`, `S`, `D` to move
- `Mouse` to aim reticle
- `LMB` to fire weapon
- `Q` and `E` to preform banking maneuver (left or right)
- Double-tap `Q` or `E` to perform a barrel roll (left or right)
</div></details>

<details class="design-documentation" open>
<summary>Gamepad</summary>
<div markdown="1">
- `Left Stick` to move
- `Right Stick` to aim reticle
- `RT` to fire weapon
- `LB` and `RB` to preform banking maneuver (left or right)
- Double-tap `LB` or `RB` to perform a barrel roll (left or right)
</div></details>

## Gameplay Loop
![]({{ site.baseurl }}/assets/images/games/on-rails/on-rails-gameplay-loop.png)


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

## Upcoming Improvements / Considerations
- ObjectPooling for frequently used GameObjects (i.e. projectiles, hazards, targets) to avoid repeated instantiation and deletion
- Cohesive visual update after prototyping stage
- Comprehensive documentation on both custom editor tools and code
- Removal of .idea folder on GitHub because I forgot to add it to the .gitignore...

## Asset Attributions
- Currently, all prototype assets are made with Unity primitive shapes
- UI: https://minkmin.itch.io/hyper-starter-pack
- Models: 
  - https://atomicrealm.itch.io/ocean-assets-starter
  - https://quaternius.itch.io/lowpoly-animated-fish
  - https://zenthrall.itch.io/psx-sea-leviathan-free-sample

## Design Documentation
Section coming soon