# TrollPlatformer

A 2D single-player platform game developed with **Unity 6.7 LTS** and **C#**.

TrollPlatformer is a small desktop platform game in which the player moves and jumps across platforms, avoids different hazards, and reaches the finish line to complete the level. The project was developed incrementally with AI-assisted planning, code explanation, and troubleshooting.

## Game Features

- **Player movement:** Move left and right using the keyboard.
- **Jumping:** Jump only while the player is grounded.
- **Hazards:** Avoid revealing spike traps, a falling spike, and a rolling spike wheel.
- **Game Over:** A failure screen appears when the player is defeated, with an option to try again.
- **Victory screen:** Reach the finish line to complete the level and play again.
- **Audio:** Background music and event-based sound effects.
- **Main Menu:** Start the game, adjust the master volume, or quit the application.
- **Windows build:** A standalone Windows version was prepared during development.

## Controls

| Key | Action |
|---|---|
| `A` or `Left Arrow` | Move left |
| `D` or `Right Arrow` | Move right |
| `Space`, `W`, or `Up Arrow` | Jump |
| Mouse | Use menu buttons and the volume slider |

## Technologies Used

- **Game Engine:** Unity 6.7 LTS
- **Programming Language:** C#
- **Physics:** Unity 2D Physics (`Rigidbody2D` and `Collider2D`)
- **Input:** Unity Input System
- **User Interface:** Unity Canvas and UI controls
- **Audio:** Unity AudioSource and AudioListener
- **AI Assistance:** ChatGPT for development guidance, code explanation, debugging support, and documentation

> AI tools were used as development assistance. The game does not require an AI model or an internet connection at runtime.

## Repository Contents

The repository currently includes the following submission files:

| File | Description |
|---|---|
| `TrollPlatformer.zip` | Project archive supplied with this submission. Extract it to inspect the packaged project files. |
| `TrollPlatformer.docx` | Application System Description report. |
| `Screenshots and demo vedio.zip` | Supporting screenshots and gameplay demonstration recording. |

## How to Open the Unity Project

1. Download and extract `TrollPlatformer.zip`.
2. If the extracted folder contains `Assets`, `Packages`, and `ProjectSettings`, open **Unity Hub**.
3. Select **Add** or **Add project from disk** and choose the extracted Unity project folder.
4. Open the project with a compatible Unity 6 version.
5. Open the `MainMenu` scene to start from the game's menu. The main gameplay scene is named `Level01`.

If the archive contains a packaged Windows build instead of the Unity source project, extract the complete build folder and run `TrollPlatformer.exe`. Keep the executable together with its accompanying `_Data` folder and required runtime files.

## Gameplay Flow

1. Launch the application and view the Main Menu.
2. Select **Start Game**.
3. Move and jump through the level while avoiding hazards.
4. If the player is defeated, use **Try Again** to restart.
5. Reach the finish line to display the **Level Completed** screen.
6. Select **Play Again** to replay the level.

## Development Notes

The project was built feature by feature. The development process included player movement and ground detection, hazard behaviours, collision handling, game-state UI, audio, menu navigation, and Windows build configuration. Features were checked in Unity during development and refined when issues were found.

## Author

**GitHub:** [@Rony60031](https://github.com/Rony60031)

## Project Status

The current submission is a playable single-level prototype. Possible future improvements include additional levels, checkpoints, a pause menu, controller support, saved audio preferences, and expanded visual effects.
