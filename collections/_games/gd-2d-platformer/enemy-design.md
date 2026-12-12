---
layout: game-section

title: "Enemy Design, Implementation, and Balancing"
date: 2026-12-11

parent_game: "gd-2d-platformer"
section_order: 2
section_summary: "Enemy Design, Implementation, and Balancing."
build_version: "v0.6.0"

asset_root: "/assets/images/games/gd-2d-platformer/"
featured_image: "enemy-design.png"
section_image: "enemy-design.png"
itch_embed_id: 21330479
itch_embed_width: 640
itch_embed_height: 380
---

[Link to Play **v0.6.0 - Enemy Design** on itch.io](https://itch.io/embed-upload/21330479?color=333333)

# Design Gym
The below playtests were performed in a design gym level, where each enemy could be observed in isolation.

### Playtest Table

| # | Problem Identified | Adjustment Made | Result |
|---|---------------|--------------------------|------------------|
| 1 | Flyer was accidentally set to having 3 HP. | Lowered flyer HP to 1 since their vertical mobility makes them more difficult to hit. | Player can defeat flyer with careful jump + fire timing. |
| 2 | Blocker was easy to kill, even when only shooting during the recovery period. | Lowered recovery time from 0.65 to 0.45. | Player can damage blocker from the front with precise timing; incentive to decide between front vs. back attack. |
| 3 | Walker was very easy to kill. | Raised walker HP from 1 to 2. | Engaging takes more time and bullets, so player can meaningfully decide to avoid or fight instead of defaulting to shooting. |