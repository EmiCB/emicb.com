---
layout: game-section

title: "Technical Reflection"
date: 2026-12-17

parent_game: "on-rails-shooter"
section_order: 1
section_summary: "My capstone technical reflection."
build_version: "v1.0.0"

asset_root: "/assets/images/games/on-rails/"
featured_image: "underwater.png"
section_image: "underwater.png"
itch_embed_id: 21560011
itch_embed_width: 980
itch_embed_height: 620
---

**Dinner for the Deep** is an on-rails shooter game set at the bottom of the ocean. You fight various marine wildlife and dodge through environmental hazards like shipwrecks and ocean mines until you reach the sharp drop off into the abyss where your final challenge lies.

## On-Rails Experience
Player flight is confined to a bounding box defined via a `BoxCollider` in the editor scene hierarchy so that it's easy to visualize and modify the play-bounds. The level scrolls towards the player (utilizing a `LevelScroller.cs` MonoBehaviour), providing the illusion that they are moving through the terrain.

Targeting is done independently from the ship movement using the mouse (or gamepad stick). In the game view, a crosshair reticle will show the current aim location (controlled by a `TargetingReticleController.cs` MonoBehaviour). This script keeps the reticle bound between the edges of the screen, and converts the screen-space reticle position into a world-space aim point for the projectiles to travel towards.

Projectiles are saved as a prefab and controlled with a `Projectile.cs` script which allows for in-editor configuration of movement speed, lifetime, and damage. When the player fires, projectile prefabs are spawned at the `WeaponPoint` transforms defined under the `Player`. These projectiles travel along the line from their weapon point to the world-space aim point until they either hit a valid, damageable GameObject, or exist longer than their defined lifetime.

## Implementation Details

#### Collision System
Collisions are handled by Unity's physics system, and interactions are set up in the project's collision matrix to avoid unintended triggers. Entities that deal damage have their colliders marked as triggers to defer to our damage system and ignore any physical collision response (still relying on Unity's physics engine to detect overlaps).

#### Health System
`Health.cs` component that attaches to each GameObject that needs a health system. The component manages the current health value, if the GameObject is defeated, and broadcasts an `OnHealthChanged` event whenever the health value is updated. This class also defines a `HealthChangedHandler(int current, int max)` delegate to allow other classes to subscribe and define their own methods for when Health changes that can use values passed from the health component through the event.

#### Damage System
The damage system hinges on the `IDamageable` interface. We're using an interface here since so many different types of GameObject need to be able to take damage or need to call the `TakeDamage()` function of a different object. Here, we can guarantee that any class implementing `IDamageable` will have a `TakeDamage()` method that can be called without all the GameObjects needing to know about each other.

```csharp
public interface IDamageable {
  void TakeDamage(int damageAmount);
}
```

#### Classes & Encapsulation
Every variable is kept `private` if possible, and has a `[SerializeField]` tag attached if it needs to be tuned or set in-editor. Methods that were part of a parent class (e.g. `Enemy.cs`) were marked as `protected` so that their children inheritors could use them (e.g. `ScoutEnemy.cs`) and `virtual` if they needed to be overridden. Values were only marked `public` if they needed to be easily accessed by other classes.

#### Enemy Types
We define a base `Enemy` class which includes any methods and functionality that would be needed for any type of enemy. Enemy types can inherit from this base class to implement their own individual behaviors / overrides. This allows the specific enemy scripts to only be responsible for that type's own behavior, while also allowing each type to be seen as an `Enemy` and have any common methods evoked by other classes that need to interact with them.

The `Enemy` base class also utilizes a `OnEnemyDestroyed` event and `EnemyDestroyedHandler(int score)` delegate to send score information to the `ScoreManager`, allowing it to update the player's HUD value.

`EnemyProfiles.cs` defines the `EnemyData` values for each enemy type so they only need to be updated in one place.

#### Enemy Encounters
`EnemyFlightPaths` were built from an array of manually placed empty GameObjects to use as `Transforms`. The enemies would travel along this defined flight path in the order in which the Transforms were placed in the array.

`EnemyFormations` were structured similarly to the flight paths: an array of manually placed Transforms. These defined where the set enemy prefab would spawn in, and would keep its position for the duration of the path.

`EnemyEncounters` accepted a formation prefab, a flight path, and a start delay. These encounters can then be used in the `EncounterSequencer.cs`, which runs through an array of `EnemyEncounters` and starts them at their defined times.

#### Boss
The boss and weakpoints are controlled by `BossController.cs`. This class defines the first and second weak points and a health percentage threshold to activate the second phase. When the boss enters the arena, the first weak point is exposed and the second one is hidden. Once the boss's health reaches the configured threshold, a larger explosion plays and the second weakpoint is revealed while the first one disappears.

#### Game State
We create a `GameState` enum to define the states our game can be in:

```csharp
public enum GameState {
  Starting,
  ScrollingLevel,
  BossTransition,
  BossBattle,
  Victory,
  Defeat
}
```

The `GameStateManager.cs` is responsible for managing the hierarchy configuration associated with each state and
broadcasting when the game state has been changed.

![]({{ site.baseurl }}/assets/images/games/on-rails/on-rails-gameplay-loop.png)
<figcaption>State diagram. The section labels can be ignored since they are all part of the ScrollingLevel state.</figcaption>

## Post-Beta Change
After the beta, I chose to **add visual feedback to the player taking damage**. I implemented this by adding and tuning a `ParticleSystem` and camera shake effect to play whenever the player takes damage.

One of the biggest issues I found from the playtest data was clarity. The worst-scoring feature on clarity was when the player took damage, and some players even noted that they were confused when they took damage or died. Another factor in picking this change was the short amount of implementation time between this submission and the playtest.

Instead of implementing all of the proposed changes from my playtest analysis, I picked two that I thought would be the most impactful: the visual damage effect and the camera shake. This meant cutting changes to the HUD and adding an audio cue.

#### **Implementing the Player Damaged VFX**
Since we implemented `ParticleSystems` for when the boss weakpoints were being hit, I decided to use a similar system to implement this for my player. I copy-pasted the `HitEffect` GameObject under the boss weakpoint and placed it as a child under the `Player`. Then, I copy-pasted the material I used for the boss particle system and tuned the colors to a more red shade to make it distinctive to the player and signal that it was a negative effect. I replayed the particles a ton of times and tuned the values into something that would be noticeable, but not distracting.

To finalize this, I added a `ParticleSystem` reference to the `PlayerDamageReceiver.cs` since this is the script that handles all incoming player damage events.

```csharp
...
[SerializeField]
[Tooltip("The particle effect to play when the player takes damage.")]
private ParticleSystem hitEffect;
...
public void TakeDamage(int damageAmount) {
  ...
  if (hitEffect != null) { 
    hitEffect.Play();
  }
}
```

#### **Implementing the Camera Shake**
To implement the camera shake, I added a custom script to the `Main Camera` that defines a `Coroutine` to perform the shake at a set intensity and duration.

```csharp
public class CameraShake : MonoBehaviour {
  public IEnumerator Shake(float shakeDuration, float shakeIntensity) {
    Vector3 originalPosition = transform.localPosition;
    float elapsedTime = 0.0f;
    
    // apply randomized offsets for the shakeDuration
    while (elapsedTime < shakeDuration) {
        float x = Random.Range(-1.0f, 1.0f) * shakeIntensity + originalPosition.x;
        float y = Random.Range(-1.0f, 1.0f) * shakeIntensity + originalPosition.y;
        transform.localPosition = new Vector3(x, y, originalPosition.z);
        elapsedTime += Time.deltaTime;
        yield return null;
    }
    
    // restore the camera's original position after the shake
    transform.localPosition = originalPosition;
  }
}
```

Then I added the reference and coroutine call into `PlayerDamageReceiver.cs`:

```csharp
...
[SerializeField]
[Tooltip("The camera that the player uses to view their ship.")]
private CameraShake mainCamera;

[Header("Camera Effect Settings")] 
[SerializeField]
[Tooltip("The duration of the shake effect in seconds.")]
private float shakeDuration = 0.5f;
[SerializeField]
[Tooltip("The intensity of the shake effect.")]
private float shakeIntensity = 0.5f;
...
public void TakeDamage(int damageAmount) {
  ...
  if (mainCamera != null) {
    StartCoroutine(mainCamera.Shake(shakeDuration, shakeIntensity));
  }
}
```

#### **Testing**
1. After implementing the VFX particle system, I played several times and ran into different objects to make sure it triggered properly and no other gameplay was affected
2. After implementing the camera shake, I played several times to tune the shake values so they were noticeable, but not distracting, and to make sure the shake and VFX triggered every time the player was hit and that no other gameplay was affected
3. I ran into both `NavigationBlock` and `Enemy` types and died a couple of times to make sure all of these damage sources were working as intended.

## Challenges
For my post-beta change, I was thinking of also adding VFX particles for enemy hits while I was adding one to the player. I thought it would be a quick change due to the damage system, but I realized in testing that when the particles are children of the enemy GameObject, they never end up playing because the GameObject gets destroyed after they're defeated. 

Unfortunately, I fixed this by deciding not to implement the feature due to time constraints. In hindsight one of the solutions I thought of was to turn off the enemy visual and collider when they're defeated, which would allow the VFX to play. Then, the enemy could be destroyed after a time (like how the lifetime of the projectiles works).

## What I Learned
- What C# properties are and how to use them
- Industry-standard game programming structure
- Building scalable tools for non-technical teammates to use
- A different approach to authoring and refactoring code

## What I Would Improve / Re-design
If development continued I would improve:

- **Boss battle** - not very interactive (boss should attack and have varying attack patterns per phase), the player can't lose, and the weakpoints were unclear
- **Player feedback** - add more visual and auditory feedback for hits, etc.
- **More enemy types** - feedback that the enemies weren't very distinct
- **UI** - player HUD is only text and numbers, which adds friction where you want to see your current status quickly (pulls attention away from gameplay)

I realized as I was writing this that I need to add a check to see if the camera is already shaking in case the player gets hit again during a shake, which could cause the camera to get offset permanently -- I never ran into this in any test runs but it should still be implemented.