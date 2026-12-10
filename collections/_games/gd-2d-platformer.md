---
layout: game

title: "Fowl Platforms"
date: 2026-12-10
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
> Players had difficulty recognizing that the shooting mechanic was a way to interact with the world until something outside of the game told them.

**Supporting Observations:**
- P01: needed the hint at 62s, tried the door at 64s, and said "I didn't know it was a door, so I just assumed it was a rectangle to jump on" (Door, 01:10). 
- P02: shot the lock at 1s, but had read the controls on the itch.io page. They said "It was a banana, so I didn't see it was a weapon until I read the controls" (Q1). 
- P03: "It looked like a banana so I didn't know it was a weapon," and they never fired their weapon.

> The level design allowed players to bypass obstacles, so the tasks often didn't test the shooting mechanic at all.

**Supporting Observations:**
- Door task: P01 jumped over it (00:01) and P03 did too (00:03).
- Enemy task: P01 pushed it off the platform and broke the pathfinding. P03 jumped on it and walked over (00:01). P02 shot it but then stood on its head.
- Wall task: P03 double-jumped via other level features (00:01). P02 got on top of the wall during the Enemy task (Enemy, 00:20) before Wall task started.

#### Retest Plan
Update the level layout so that it can teach double jumping, stunning enemies, opening doors, and climbing walls in isolation and in a more intuitive sequence.

I will test with a new batch of players who have no previous experience with this game, and keep the hint and task cutoff times consistent (as well as the neutral task prompts). I would also like to re-test separately with the previous playtesters afterwards if possible, just to get feedback on the changes from players who do have previous expereince.

### Playtest Document
Based on the document provided in class, I built a custom web tool with built-in timers to more easily record and synthesize playtest data.

[View Playtest Document for v0.4.1]({{ site.baseurl }}/assets/documents/gd-2d-platformer/shooting_mechanic_playtest_results-v0.4.1.pdf?v={{ site.time | date: "%s" }})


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