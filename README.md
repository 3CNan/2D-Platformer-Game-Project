# 2D Platformer: Component-Driven Engineering 🎮
A Unity-based 2D platformer featuring modular C# architecture, custom physics integration, and a progressive state-driven Boss AI.
> **Technical Showcase Note**: This repository is a **technical prototype** designed to demonstrate software engineering patterns in Unity. While level design is kept minimalist, the underlying systems (AI, State Management, Persistence) are built with scalability and decoupled architecture as primary goals.

> **Key Engineering Focus**: Scalable manager patterns, Finite State Machines (FSM), and persistent data management for high-performance gameplay.

---

## Playable Demo (macOS)
The latest stable build is available for download. 
* **Download**: [Latest Release v1.0](https://github.com/3CNan/2dPlatformerGameProject/releases)
* **Note**: Right-click the `.app` and select **Open** to bypass macOS developer verification.

---

## Technical Highlights
* **State-Driven AI**: Implemented an enum-based Finite State Machine (FSM) for complex Boss behaviors and difficulty scaling.
* **Decoupled Architecture**: Utilized **Singleton** and **Manager patterns** to isolate UI, Audio, and Game Logic, ensuring low coupling and high maintainability.
* **Custom Physics**: Rigidbody2D-driven movement with precision ground detection via `Physics2D.OverlapCircle` and LayerMasks.
* **Persistence**: Engineered a robust save/load system using `PlayerPrefs` for level unlocks and speedrun record tracking.

---

## Tech Stack
* **Engine**: Unity 2022.x (2D Core)
* **Language**: C# (.NET)
* **Key Modules**: Physics2D, Tilemap, Cinemachine, TextMeshPro, AudioSystem.
* **Standard**: Component-Based Design (ECS-inspired).

---

## Deep Dive: Architecture & Implementation

<details>
<summary><b>1. Software Design Patterns & Management</b></summary>

### Architectural Patterns
* **Singleton Pattern**: Centralized managers (`PlayerController`, `LevelManager`, `UIController`) provide global state access while maintaining a single source of truth.
* **State Machine (FSM)**: The `BossTankController` uses a state-driven approach (`shooting`, `hurt`, `moving`, `ended`) to handle complex transitions and difficulty scaling based on player performance.
* **Manager Pattern**: Segregated core logic into dedicated managers for level progression, audio randomization (with pitch shifting), and UI reactivity.

</details>

<details>
<summary><b>2. Physics & Gameplay Systems</b></summary>

### Movement & Mechanics
* **Kinematic Handling**: Integrated double-jump logic, knockback mechanics, and input gating for cinematic transitions.
* **Transform Parenting**: Implemented a robust moving platform system using collision-based parenting to preserve relative velocity.
* **Asynchronous Flows**: Leveraged C# Coroutines for non-blocking respawn cycles and level transition fades, ensuring a smooth user experience.

</details>

<details>
<summary><b>3. AI Logic & Entity Behaviors</b></summary>

### Advanced Enemy AI
* **Modular Patrolling**: Waypoint-based systems for ground enemies with randomized wait times to prevent predictable patterns.
* **Aggro & Chase**: Flying enemies utilize distance-based thresholds and `Vector3.MoveTowards` interpolation for smooth target tracking.
* **Progressive Difficulty**: The Boss system dynamically adjusts parameters (`shotSpeedup`, `mineSpeedup`) on each hit, increasing technical challenge through state updates.

</details>

<details>
<summary><b>4. Data Persistence & Tooling</b></summary>

### Persistence Layer
* **PlayerPrefs Integration**: Tracks level unlock states, gem counts, and best completion times (formatted to `F2` precision).
* **Graph-Based Navigation**: The Level Select system uses a node-based graph (`MapPoint`) for directional navigation and achievement validation.

</details>

---

## Project Organization
* **Core Systems**: Player logic, Health management, Level orchestration.
* **AI Controllers**: Distinct controllers for Ground, Flying, and Boss entities.
* **Utility & Infrastructure**: Camera clamping, parallax scrolling, and audio randomization.

---

## How to View
1.  Open the `Assets/` folder to explore C# scripts organized by system.
2.  Key logic files: `PlayerController.cs`, `LevelManager.cs`, `BossTankController.cs`.
3.  *Note: High-quality assets (Sunnyland) provided by Ansimuz.*

---

## Future Scalability
The modular architecture allows for seamless expansion:
* **Scriptable Objects**: Transitioning item/enemy data to ScriptableObjects for easier content creation without code changes.
* **Input System**: Migrating to the new Unity Input System for cross-platform controller support.
* **Level Streaming**: Implementing asynchronous additive scene loading for larger, interconnected worlds.