# Implementation Details: Game Structure

The `Game` struct is the central "Brain" of the application. It acts as the primary state container and orchestrator, owning all the data required to run the simulation. In Rust, this centralized ownership prevents data fragmentation and makes it easier to pass the entire world state to systems like the Renderer or the Combat handler.

## Overview
The `Game` struct manages the transition between different logical states (e.g., from exploring a map to fighting a monster) and ensures that all entities are updated according to the current level's rules.

---

## Data Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `current_level` | `u32` | Tracks the current dungeon depth. Used for scaling and seeding. |
| `player` | `Player` | The persistent state of the user-controlled hero. |
| `map` | `Map` | The physical layout of the current level. |
| `entities` | `Vec<Entity>` | A list of all active NPCs, monsters, and items on the map. |
| `game_state` | `GameState` | An enum that determines how input and output are handled. |

---

## Field Details

### Current Level
* **Function:** Serves as a difficulty multiplier. 
* **Logic:** When the level increases, the `Game` struct triggers a new map generation cycle and clears the previous level's `entities` list.

### Player
* **Persistence:** Unlike the Map, the `Player` struct persists across the entire game session.
* **Responsibilities:** Stores HP, XP, inventory, and the player's current `(x, y)` coordinate. It is the only entity that the `Game` struct treats as a unique, non-vectorized object.

### Map
* **Storage:** Uses a 1D Vector for performance, representing a 2D grid.
* **Responsibilities:** Handles "Static" collision (walls vs. floors). It provides the `is_blocked(x, y)` logic used by the movement system.

### Entities
* **Collection:** A `Vec` of the `Entity` enum.
* **Interactions:** This list is iterated during the "Monster Turn" phase. Each entity's position is checked against the Player's position to trigger interactions like opening a chest or starting a fight.

### Game State
* **Flow Control:** A state machine using an Enum:
    * `MainMenu`: The game is waiting for the user to start.
    * `Playing`: The standard exploration mode.
    * `Combat`: A focused state where movement is disabled in favor of combat actions.
    * `GameOver`: The state triggered when Player HP reaches zero.

---

## Development Changes (Architectural Log)

*   **Planned - Structural Foundation:** 
    *   Implemented the `Game` struct as the sole owner of `Map` and `Player` to satisfy the Rust Borrow Checker.
    *   Defined `GameState` to separate menu logic from gameplay logic.
