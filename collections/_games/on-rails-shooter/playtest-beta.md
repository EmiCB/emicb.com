---
layout: game-section

title: "Playest Review: v0.3.0 Beta"
date: 2026-12-17

parent_game: "on-rails-shooter"
section_order: 2
section_summary: "summary"
build_version: "v0.3.0 Beta"

asset_root: "/assets/images/games/on-rails/"
featured_image: "underwater.png"
section_image: "underwater.png"
itch_embed_id: 21516827
itch_embed_width: 1280
itch_embed_height: 720
---

## Playtest Information
I conducted this playtest by sending the game and feedback form to a group chat of my friends who have never seen this game before. ...

Playtest Survey Response URL:
Exported Raw Data: 
Link to v0.3.0 - Beta on itch.io: 

## Playtest Findings
### Tester Demographics
- 4 playtesters from my group of friends
- 4/4 used mouse and keyboard, 0/4 used controller
- varying experience with on-rails shooter games (1/4 never, 2/4 sometimes, 1/4 often)
- 3/4 playtested independently on their own devices, 1/4 playtested on my device where I set up the game and survey, with me observing

### Stats at a Glance
Here's a quick breakdown of all the survey questions that were rated on a numerical scale. For each one, a lower score is more negative and a higher score is more positive.

|Question|P01|P02|P03|P04|Avg|
|-|-|-|-|-|-|
| On-rails shooter experience | 4 | 1 | 3 | 3 | **2.75** |
| Understood movement | 4 | 3 | 4 | 4 | **3.75** |
| Movement responsiveness | 5 | 4 | 2 | 4 | **3.75** |
| Understood aiming | 3 | 4 | 4 | 3 | **3.5** |
| Could tell projectiles hit | 4 | 5 | 3 | 4 | **4.0**|
| Could tell they got hit | 2 | 3 | 2 | 2 | **2.25** |
| Boss Fairness | 5 | (3)* | 5 | 2 | **4.0** (n=3) |

> *Note: P02 reported that they never reached the boss, but still answered this question, so I'm omitting this result from the average. In future surveys, I will make this question optional if the player was not able to reach the boss.

And here's a quick breakdown of non-numerical survey answers as pie charts:
![]({{ site.baseurl }}/assets/images/games/on-rails/chart-playtime.png)
![]({{ site.baseurl }}/assets/images/games/on-rails/chart-barrelroll.png)
![]({{ site.baseurl }}/assets/images/games/on-rails/chart-boss.png)
![]({{ site.baseurl }}/assets/images/games/on-rails/chart-enemies.png)
![]({{ site.baseurl }}/assets/images/games/on-rails/chart-difficulty.png)
![]({{ site.baseurl }}/assets/images/games/on-rails/chart-restart.png)

### Most Easily Understood Features
Based on the data above and the free response answers, I can conclude that the easiest features to understand were:
- **Movement** - with an average of 3.7
- **Seeing projectile hits** - with an average of 4.0
- **Difficulty scaling** - 3/4 playtesters reported it "ramped up well", 1/4 reported "too easy throughout"
  - This could also be supported by 3/4 players restarting 1-2 times and 1/4 players restarting 2-5 times. All players had to restart at least once.
- **End screen** - in "Did you win or lose, and was it clear why?" players mentioned the end screen as a clear result indicator

### Most Confusing Features
Based on the data above and the free response answers, I can conclude that the most confusing features were:
- **Knowing when the player got hit** - with the lowest average of 2.25; P01 and P03 also mention this in their free text responses
- **Boss battle objectives** - P03 and P04 responded that they didn't know what to do, and both of them noted that they thought the weak point was unclear and felt disconnected
- **Barrel rolls & banking** - P02 and P04 reported not using these at all, while P03 missed it early but figured it out later. P01 was the only player that used both

### Satisfying / Enjoyable Experiences
- Barrel rolls
- Dodging and killing enemies
- Improving high score

### Frustrating / Incomplete Experiences
- Obstacle hitboxes felt unfair
- Enemies outran bullets
- Shots sometimes didn't register unless aimed at an object's center
- Boss had no attacks or lose condition
- Dying

### Main Findings
1. **Damage feedback was missing clarity** - 3/4 players rated the feedback from getting hit a 2/5. Some reported that they were confused on how they took damage in the free response sections.
2. **Boss weakpoints weren't easily readable** - The players who completed the boss fight noted that they initially misread the weakpoint orb, and only P03 noticed there was a phase change.
3. **Barrel roll / banking wasn't being used** - 2/4 players never used this feature, and P03 reported that they felt it wasn't essential to the gameplay.
4. **Enemies lack variety** - No players marked that the enemies were all distinct.

### Surprising Results
- **Shot accuracy varying with ship's position** - P03 observed that sometimes the shot accuracy would change depending on where the ship was positioned, which is not intended behavior and needs to be replicated and further investigated.
- **Boss rated as very fair** - 2/4 players rated the boss as "very fair", although many players had trouble understanding the weak points and noticing the phase changes. P03 also noted that it's not possible to lose to the boss since it has no attacks.
  - This could also be due to a poorly constructed question, since "fairness" may be unclear wording.

### Intent vs. Experience
- **Boss weakpoints** - these were intended to be objectives, but completely missed on the clarity since most players read them as decoration.
- **Boss phase changes** - these were intended to be noticeable with the changing location of the weak point, but only 1/3 of the players who entered the boss fight noticed them.

### Most Important Issues
1. **Clarity** - this is a prevailing issue that shows up in multiple ways:
  - Not enough feedback when taking damage
  - Not enough feedback when hitting an enemy
  - Not recognizing weakpoints as areas to shoot
2. **Unfair hitboxes** - players should not get hit if they avoid the visible object model
3. **Inaccurate aiming** - projectiles should travel to the point where the reticle is aiming
4. **No boss battle tension** - the boss has no attacks, making losing in this state impossible and removing the tension form this encounter

### Suggestions That Need Additional Time / Are Out of Scope
- Adding boss attack patterns (suggested by P03)
- Adding more weak points and repositioning (suggested by P04)

## Feedback Interpretation & Future Iteration
### **Change 01:** Feedback When Taking Damage
#### **Problem:**
Players reported confusion and not being able to tell when they got hit by something. This was the lowest rated feature out of the clarity questions.

#### **Proposed Change(s):**
- adding a visual flash on the player model
- adding a tint or screen shake
- updating the health HUD display to a visual bar instead of just numbers to read in the corner
- adding a sound effect when a player is damaged

#### **Expected Improvement:** 
Players will more quickly realize when they take damage and will be able to figure out which enemy or obstacle hit them.

#### **Implementation Difficulty:**

| Feature | Difficulty |
|-|-|
| visual flash on player model | small revision |
| tint or screen shake | small revision |
| update HUD health display | small revision |
| add sound effect when a player is damaged | larger feature |

#### **Impacted Systems:**
- Player - `PlayerDamageReceiver`
- Camera
- HUD
- Audio system (not currently present in this version of the game, so I would need to create a new layered audio system to control SFX, background music, etc.)

#### **Test Plan:**
1. Test each change as they are implemented to see if they are working in isolation
2. Test all changes together
3. Regression testing
4. Playtest with both new and returning players

### **Change 02:** ...
> I'm planning to come back to this analysis and fill out more changes that could be made since I received a lot of actionable feedback, but don't have enough time to write out everything currently.