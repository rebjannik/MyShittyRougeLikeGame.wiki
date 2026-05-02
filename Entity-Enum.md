# Implementation Details: Entity Enum

The `Entity` Enum represents all dynamic, interactable objects on the map that are not the Player. Using an Enum allows the game to store different types of objects (Monsters, Chests, Traps) in a single `Vec<Entity>`, simplifying the rendering and collision loops.

## Overview
In a traditional OOP approach, you might use a base class `GameObject`. In Rust, we use an Enum to group distinct types that share a common "space" but have different "data." Each variant of the Enum can hold its own unique struct of information.

---

## Enum Variants

| Variant | Data Payload | Description |
| :--- | :--- | :--- |
| `Monster` | `MonsterStats` | An aggressive NPC that moves and attacks. |
| `Chest` | `LootTable` | A container that provides items when opened. |
| `Door` | `DoorState` | An object that blocks movement until "Opened." |

---

## Variant Details

### Monster
* **Data:** Contains a `Stats` struct (similar to the Player) and a visual glyph (e.g., `'g'` for Goblin).
* **Behavior:** During the "Monster Turn" phase, the `Game` loop iterates through all `Entity::Monster` variants to calculate their next move toward the player.

### Chest
* **Data:** Contains a `Vec<Item>` or a reference to a `LootTable` ID.
* **Logic:** When the player's position overlaps with a Chest, the `GameState` may switch to a "Loot Screen" or simply add the items to the `Player.inventory`.
* **State:** Can be `Open` or `Closed`.


### Door
* **Data:** A boolean `is_open`.
* **Interaction:** Acts as a `Wall` when closed and a `Floor` when open. This allows for simple tactical positioning (choke points).

---

## Integration with Game Struct

The `Game` struct handles these entities via a "Filter" pattern:

1. **Rendering:** `for e in &entities` -> Match the variant and draw the correct glyph.
2. **Combat:** If the player moves into a tile, the game checks: `if let Some(Entity::Monster(m)) = get_entity_at(x, y)` -> Start combat.
3. **Cleanup:** After combat, if a Monster's HP is 0, the `Game` struct removes that specific index from the `Vec<Entity>`.

---

## Development Changes (Architectural Log)

*   **Planned- The Enum Shift:**
    *   Moved away from separate `Vec<Monster>` and `Vec<Chest>` to a unified `Vec<Entity>` to ensure only one entity can occupy a tile at a time.
