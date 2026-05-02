# Welcome

Welcome to the wiki of my first game! It is a roguelike game based on **D&D combat logic**. 

To see where development currently stands, visit the [Project Planning](https://github.com/rebjannik/MyShittyRougeLikeGame/projects?query=is%3Aopen) site. To learn how to install and run the project, check out the [ReadMe](https://github.com/rebjannik/MyShittyRougeLikeGame/blob/main/README.md).

> **Note:** This project is currently in the **Planning Stage**. No playable build exists yet. Development will strictly follow **Test-Driven Development (TDD)** principles and will be implemented using a Rust-idiomatic OOP approach.

---

## 🏗️ Core Structures
These pages define the **Data** and **State** of the game:
*   [[Implementation Details: Game Structure]] – The "Brain" of the game.
*   [[Implementation Details: Player Structure]] – The hero's stats, class, and progression.
*   [[Implementation Details: Entity Enum]] – Monsters, Chests, and interactable objects.

## ⚙️ Logic Modules
These pages define the **Systems** that act upon the data:
*   **`map_gen`**: Algorithms for procedural cave systems (Drunkard's Walk).
*   **`combat`**: D&D-style dice rolls, modifiers, and damage logic.
*   **`input`**: Keyboard handling and intent translation.
*   **`Renderer`**: The visual pipeline for drawing the world to the terminal.

---

## 🛠️ Tech Stack
*   **Language:** Rust
*   **Architecture:** Struct-based OOP (Data/Logic separation)
*   **Testing:** Integrated Rust `#[cfg(test)]` suites.
