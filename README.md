Capsi-Endless runner

This is a 3D Endless Runner Prototype made in Unity.
The player runs forward automatically, can switch lanes, and jump to avoid obstacles. The game continues until the player collides with an obstacle.

It is inspired by Subway Surfers, created as a learning project for practicing Unity game development.


-Controls

Arrow Keys

← → Move Left

→ → Move Right

↑ → Jump

-UI Buttons

Start → Begin the game

Replay → Restart after Game Over


-PlayerController.cs

Handles movement (forward, lane switching, jumping).

Applies gravity for realistic jump/fall.

Detects collision with obstacles.

-GameManager.cs

Controls game states: Start, Running, Game Over.

Manages Score and High Score using PlayerPrefs.

Shows/hides UI panels (Start Panel, Game Over Panel).

-SectionControl.cs

Spawns new ground sections when the player moves forward.

Destroys old ground sections to save memory.


Asset Sources

Models & Prefabs

Player Capsule (Unity default primitive)

Ground & Lane sections (Unity Cube/Mesh with materials)

Obstacles(Socket_train_Prefab/Barrel_Prefab) from Unity Asset

UI

TextMeshPro for score and UI text

Panels created with Unity UI system


Assets/
 Scripts/
 PlayerController.cs
 GameManager.cs
 SectionControl.cs
 CollisionTrigger.cs
 CameraFollow.cs

 
 ├── Prefabs/
 Player.prefab
 GroundSection.prefab
 Obstacle.prefab
 
 ├── UI/
 StartPanel
 GameOverPanel
 ScoreText (TMP)
 
 ── Scenes/
 MainScene.unity



 Gameplay Flow

Start Panel appears → press Start.

Player runs forward automatically.

Use arrow keys to avoid obstacles.

Score increases with distance.

Collision with obstacle → Game Over Panel appears with:

Current Score

High Score

Buttons (Replay)


Open with Unity Hub → Unity 2021.3+ recommended.

Open MainScene.

Press Play to run the game.



