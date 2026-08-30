# 3D Endless Run

3D Endless Run is a Unity-based endless runner game built around a simple but addictive loop: survive as long as possible by jumping over incoming obstacles while the score steadily climbs.

The project is structured as a lightweight arcade prototype, but it already includes the main pieces needed for a playable runner experience:

- A player controller with jump input for mouse clicks and mobile taps
- An obstacle spawner managed by a central game manager
- A score system that increases over time while the game is running
- A UI play button to start the session
- Unity UI, TextMeshPro, the Input System, and URP support

## Gameplay Overview

The game begins in a paused or ready state with the player hidden or inactive and a play button visible. When the player starts the game, the following happens:

1. The player is enabled.
2. The play button is hidden.
3. Obstacles begin spawning repeatedly at a spawn point.
4. The score starts increasing once per second after a short delay.
5. The player taps or clicks to jump over obstacles.
6. If the player collides with an obstacle, the game reloads the main scene.

The overall design is intentionally simple and direct, making it a strong base for further expansion with features like lane switching, power-ups, increasing difficulty, better HUDs, animations, sound effects, and high score tracking.

## Screenshots

<table>
  <tr>
    <td><img src="Screenshots/img11.jpeg" width="300"/></td>
    <td><img src="Screenshots/img12.jpeg" width="300"/></td>
    <td><img src="Screenshots/img13.jpeg" width="300"/></td>
  </tr>
</table>


## Core Features

### Endless Runner Loop

The project is built around a forward-moving obstacle challenge. Obstacles are spawned at regular random intervals, creating an endless sequence of hazards that the player must avoid.

### Cross-Platform Jump Input

The player jump logic uses Unity's Input System, which supports both desktop mouse input and touch input on mobile devices. This makes the same gameplay logic usable across PC and Android-style touch input without relying on the legacy `Input` API.

### Score Tracking

The `GameManager` maintains a running score and updates a TextMeshPro UI label so the player can see progress during the run.

### Simple Game Flow

The game flow is controlled centrally by the `GameManager`:

- show the play button at startup
- start the obstacle coroutine when the game begins
- enable the player object
- increment score on a repeating timer

## Project Structure

### Important Scenes and Assets

- `Assets/Scenes/` - Unity scenes for the project
- `Assets/Scripts/` - gameplay scripts
- `Assets/Materials/` - material assets
- `Assets/TutorialInfo/` - Unity tutorial/readme helper assets
- `Packages/manifest.json` - package configuration
- `ProjectSettings/` - Unity project settings

### Key Scripts

#### `GameManager`

Controls the main game loop:

- starts the run
- activates the player
- hides the play button
- spawns obstacles with a coroutine
- updates the score over time

#### `PlayerController`

Controls player interaction:

- reads mouse and touch input through the Input System
- triggers a jump when the player presses the screen or clicks
- checks ground collisions to allow jumping only when grounded
- reloads the scene if the player hits an obstacle

#### `Obstacle`

Controls obstacle motion:

- moves the obstacle forward every frame
- is intended to clean itself up after leaving the camera view

## Requirements

This project targets:

- Unity 6000.0.82f1
- Input System package
- TextMeshPro
- Universal Render Pipeline (URP)

The project manifest also includes Unity packages for editor integration, testing, multiplayer center, and other standard Unity modules.

## Getting Started

### Open the Project

1. Open Unity Hub.
2. Add the project folder: `3D Endless Run`.
3. Open it with Unity 6000.0.82f1 or a compatible version.
4. Let Unity import assets and refresh packages.

### Run the Game

1. Open the main game scene from `Assets/Scenes/`.
2. Press Play in the Unity Editor.
3. Use the on-screen play button to start a session.
4. Click or tap to jump.
5. Avoid obstacles for as long as possible.

## Scene Setup Reference

The current gameplay scene is built around these objects:

- `Main Camera`
- `Directional Light`
- `Global Volume`
- `Ground`
- `Player`
- `Obstacle`
- `GameManager`
- `SpawnPoint`
- `Canvas`
  - `scoreText`
  - `PlayButton`
- `EventSystem`

The `GameManager` expects references to an obstacle prefab, a spawn point, the score label, the play button, and the player object. If any of these are missing, gameplay will not start correctly.

## Controls

- Desktop: left mouse click to jump
- Mobile: tap the screen to jump

## Gameplay Logic Details

The game is designed around a minimal set of runtime systems:

### Player Movement

The player uses a `Rigidbody` for jumping. A jump impulse is applied when input is detected and the player is currently grounded.

### Obstacle Spawning

The `GameManager` continuously spawns obstacle prefabs at the configured `SpawnPoint`. Spawn timing is randomized between roughly half a second and two seconds, which creates an unpredictable rhythm.

### Scoring

The score increases once per second after the game starts. This keeps the scoring model simple and makes survival the main objective.

### Game Over Behavior

When the player hits an obstacle, the scene reloads. This resets the run and gives the player a clean restart.

## Notes for Further Development

This project is a strong starting point for additional runner features. Useful next upgrades could include:

- faster obstacle spawning over time
- lane-switching movement instead of only jumping
- animated player and obstacle models
- sound effects and music
- better game over and restart UI
- pause menu and restart menu
- high score saving with PlayerPrefs or a save system
- mobile-friendly input prompts and haptics

## Known Implementation Notes

- The project uses the new Input System, so legacy `UnityEngine.Input` calls should be avoided.
- UI sprites must be imported as sprites before they can be assigned to Button image slots.
- The obstacle cleanup method should be named with Unity's expected callback casing if you want `OnBecameInvisible` behavior.

## License

This repository is licensed under the MIT License. See the `LICENSE` file for full terms.
