---
layout: game

title: "Fowl Platforms"
date: 2026-12-04
date_range: "October 2026"
category: coursework
course: "GSD 511"
status: in-development
page_complete: false

asset_root: "/assets/images/games/gd-2d-platformer/"
featured_image: "platform.png"
itch_embed_id: 21094999
itch_embed_width: 640
itch_embed_height: 380
videos:
gallery:

# Technical Tags
tags:
- Godot
- GDScript
- Web

# Design Focus Tags
design_tags:
- Level

# Team Info
team_type: "solo"
my_role: "Programmer"

links:
- name: "Play on itch.io"
  url: "https://emicb.itch.io/gd-2d-platformer"
  icon:
---

Platformer project for my GSD 511 course.

<!--more-->

Platformer project for my **GSD 511: Game Development I** course. More description will be added once it takes more shape outside of the tutorial videos.

## Features

<details class="design-documentation" open>
<summary>Controls</summary>
<div markdown="1">
- Move with `A`, `D`
- Jump with `SPACE`
- Interact with `E`
- Fire with `LMB`
- Fire charged shot by holding `LMB`
- Fire burst shot with `F`
- Reload with `R`
- Quit with `ESC`
  - Note: Godot's `get_tree().quit()` will freeze web embeds, so please refresh the page after using this functionality
- Reload the level with `~`
</div></details>

<details class="design-documentation">
<summary>Features by Version</summary>
<div markdown="1">
### v0.4 - Lecture Version + Shooting Mechanic & Reskin Implementation (Updated)
- Shooting doors will unlock them
- Shooting walls creates platforms so players can build vertical ladders

### v0.3 - Lecture Version + Shooting Mechanic & Reskin Implementation
- Enemies traverse platforms and do not fall off edges
- Weapon can be picked up and equipped
- Multiple firing variations:
  - Default - single projectile
  - Burst - 3 projectiles in short sequence
  - Charge - consumes 2 projectiles, fires a more powerful shot after charging for a time
- Projectiles stun enemies on hit and give a visible sprite indication

### v0.1 - Lecture Version
- Main menu utilizing Godot's UI system and `Theme` resource
- Basic player movement and jumping
</div></details>

## User Testing
[Link to Play v0.4.1 - Shooting Mechanic Playtest](https://itch.io/embed-upload/21094999?color=333333)

### Summary of Findings

### Playtest Document

## Level Design & Lighting
link to specific build version

### 2D Concept Sketch

### Engine Version

### Annotated Player-Perspective Screenshots

### Design Rationale Table

### Sketch-to-Build Fidelity Check

### Design Summary

## Asset Attribution
- All artwork from [Rocky Roads by Esssam on itch.io](https://essssam.itch.io/rocky-roads)