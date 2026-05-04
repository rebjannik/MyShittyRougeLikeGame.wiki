# Module: input

This module captures raw hardware events (keyboard presses) and translates them into "Intents" that the `Game` struct can understand.

## Input Mapping
| Key | Intent |
| :--- | :--- |
| `W` / `Up` | Move Player North |
| `S` / `Down` | Move Player South |
| `E` | Interact (Open Chest/Door) |
| `Esc` | Open Menu / Exit |

## Responsibilities
- **State Awareness:** Ensuring `W` moves the player during `GameState::Playing` but navigates buttons during `GameState::MainMenu`.
- **Input Cleaning:** Removing duplicate key-press events to prevent "double-moving."

## TDD Focus
- Test that the `input` handler returns a `MoveNorth` command when 'W' is passed as a mock event.