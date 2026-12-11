---
layout: game-section

title: "Level Design & Lighting"
date: 2026-12-10

parent_game: "gd-2d-platformer"
section_order: 1
section_summary: "Based on playtesting, I created a concept sketch, translated it into Godot, and added lighting and level decorations to guide the player."
build_version: "v0.5.0"

asset_root: "/assets/images/games/gd-2d-platformer/"
featured_image: "cover.png"
section_image: "cover.png"
itch_embed_id: 21293479
itch_embed_width: 640
itch_embed_height: 380
---

[Link to Play v0.5 - Level Design](https://itch.io/embed-upload/21293479?color=333333)

## Level Design & Lighting
This level uses strategically placed lighting and arrow sign objects to help the player determine *what they should look at* and *where they should go next*. Light sources are positioned on areas that I want to draw attention to, like the weapon pickup (GL1), the tops of the climbable walls (GL2, GL3), and the level exit (GL4). Since the rest of the level is dimmer, the lit spots stand out. 

The arrow signs show the player where to go. The first two sit at the bottoms of the the climbable walls (GA1, GA2) so players notice that they need to find a way to get to the top of them. The last arrow sign (GA3) points toward the exit since it's not visible on the player's screen yet. The lights are meant to pull the player's attention to a spot, and the signs are set up to tell them what to do once they get there.

The biggest change from my sketch to the engine build was scale. I planned for one tile per square on the sketch, but that felt way too cramped with the player's movement, so each square became 4 engine tiles. That gave the lighting and landmarks some more room to be placed, and it let me connect the top layer to cut off an unintended double-jump shortcut.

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