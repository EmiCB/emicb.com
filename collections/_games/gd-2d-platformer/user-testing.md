---
layout: game-section

title: "User Testing"
date: 2026-12-10

parent_game: "gd-2d-platformer"
section_order: 4
section_summary: "Players didn't realize the shooting mechanic was a way to interact with the world until something outside of the game told them."
build_version: "v0.4.1"

asset_root: "/assets/images/games/gd-2d-platformer/"
featured_image: "playtest-version.png"
section_image: "playtest-version.png"
itch_embed_id: 21094999
itch_embed_width: 640
itch_embed_height: 380
---

[Link to Play **v0.4.1 - Shooting Mechanic Playtest** on itch.io](https://itch.io/embed-upload/21094999?color=333333)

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
