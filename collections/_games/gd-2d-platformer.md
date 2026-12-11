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
featured_image: "cover.png"
itch_embed_id: 21293479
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
This level uses strategically placed lighting and arrow sign objects to help the player determine *what they should look at* and *where they should go next*. Light sources are positioned on areas that I want to draw attention to, like the weapon pickup (GL1), the tops of the climbable walls (GL2, GL3), and the level exit (GL4). Since the rest of the level is dimmer, the lit spots stand out. 

The arrow signs show the player where to go. The first two sit at the bottoms of the the climbable walls (GA1, GA2) so players notice that they need to find a way to get to the top of them. The last arrow sign (GA3) points toward the exit since it's not visible on the player's screen yet. The lights are meant to pull the player's attention to a spot, and the signs are set up to tell them what to do once they get there.

The biggest change from my sketch to the engine build was scale. I planned for one tile per square on the sketch, but that felt way too cramped with the player's movement, so each square became 4 engine tiles. That gave the lighting and landmarks some more room to be placed, and it let me connect the top layer to cut off an unintended double-jump shortcut.

[Link to Play v0.5 - Level Design](https://itch.io/embed-upload/21293479?color=333333)

<details class="design-documentation">
<summary>Concept Sketch vs. Engine</summary>
<div markdown="1">

### 2D Concept Sketch
![]({{ site.baseurl }}/assets/images/games/gd-2d-platformer/fowl-platforms-lvl1-concept-diagram.svg)

### Engine Version
![]({{ site.baseurl }}/assets/images/games/gd-2d-platformer/fowl-platforms-lvl1-engine-version.png)

### Sketch-to-Build Fidelity Check
When re-creating my concept sketch in-engine, I found that I needed to make several modifications:
- each square in the sketch now maps to 4x engine tiles (planned to be 1 tile per square)
  - this scale change makes the level more appropriate for the player's in-game movement
- connected top layer to prevent unintended double-jumping shortcuts
- added lighting and guiding landmarks
  - didn't have these in the initial concept sketch, but found natural places when building in engine
</div></details>

<details class="design-documentation">
<summary>Design Rationale</summary>
<div markdown="1">

### Annotated Player-Perspective Screenshots
![]({{ site.baseurl }}/assets/images/games/gd-2d-platformer/lvl1-player-perspective-1.png)

![]({{ site.baseurl }}/assets/images/games/gd-2d-platformer/lvl1-player-perspective-2.png)

![]({{ site.baseurl }}/assets/images/games/gd-2d-platformer/lvl1-player-perspective-3.png)

![]({{ site.baseurl }}/assets/images/games/gd-2d-platformer/lvl1-player-perspective-4.png)

### Design Rationale Table

| # | Element Added | Intended Player Behavior | Visual Principle |
|---|---------------|--------------------------|------------------|
| GL1 | Light Source | Notice weapon pickup | Contrast |
| GL4 | Light Source | Notice level exit | Contrast |
| GA2 | Arrow Sign | Notice climbable wall | Leading line |
| GA3 | Arrow Sign | Move toward exit (not yet visible) | Leading line |

Note: number codes match the annotations in the player perspective screenshots (e.g. GL1 -> "Guide Light 1")

</div></details>

## Asset Attribution
- All artwork from [Rocky Roads by Esssam on itch.io](https://essssam.itch.io/rocky-roads)