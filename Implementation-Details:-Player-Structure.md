# Implementation Details: Player Structure

The `Player` struct is the primary data model representing the user's avatar. It is a persistent entity within the `Game` state, meaning its core data (except for temporary position) travels with the user as they descend through different dungeon levels.

## Overview
Unlike generic NPCs or monsters, the `Player` struct is designed to handle complex progression systems, including experience points (XP), skill leveling, and class-specific attributes. It acts as the anchor for the camera and the origin point for all player-initiated game events.

---

## Data Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `name` | `String` | The character's name chosen at creation. |
| `class` | `PlayerClass` | An Enum defining the player's archetype (Fighter, Rogue, Mage). |
| `position` | `Point { x, y }` | The current coordinate on the map grid. |
| `stats` | `Stats` | A nested struct containing HP, XP, Strength, etc. |
| `inventory` | `Vec<Item>` | A collection of items currently carried by the player. |
| `skills` | `Vec<Skill>` | A list of unlocked special abilities or passive bonuses. |

---

## Field Details

### Player Class
* **Logic:** An Enum that acts as a "Modifier Template." 
* **Impact:** Determines starting HP, weapon proficiencies, and the rate at which certain stats increase during level-ups.

### Position
* **Tracking:** Uses a simple `Point` struct with `i32` coordinates.
* **Separation of Concerns:** By keeping position inside the Player struct rather than the Map grid, we can easily update the player's location without modifying the static world data.

### Stats (The Engine)
* **Health (HP):** Includes `current_hp` and `max_hp`. 
* **Experience (XP):** Tracks progress toward the next character level. 
* **Attributes:** D&D inspired stats (Strength, Stealth, Senses, Stamina, etc.) used to calculate combat modifiers.

### Inventory
* **Storage:** A dynamic `Vec` of `Item` structs. 
* **Capacity:** May be limited by a "Weight" or "Slot" logic handled in the `Player` implementation methods.
* **Interaction:** Items can be `Equipped` (modifying stats) or `Consumed` (restoring HP).

---

## Development Changes (Architectural Log)

*   **Planned - Modular Stats:** 
    *   Decided to move HP and XP into a separate `Stats` struct to allow the same logic to be reused for Monsters later.
    *   Switched position tracking to a dedicated `Point` struct to allow for easier vector math (calculating distance to enemies).