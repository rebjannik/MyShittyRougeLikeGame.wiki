# Module: combat

The `combat` module handles all interactions involving health reduction and experience gain. It is heavily inspired by D&D 5e logic.

## Logic Flow: 
### The Attack Roll
1. **Accuracy Check:** Roll dice - check for hit, etc
2. **Damage Calculation:** If it hits, roll weapon dice (e.g., 1d8) + modifiers.
3. **Health Update:** Subtract damage from the target's `current_hp`.

### The Defence roll
1. **Accuracy Check:** Roll dice - check for hit, etc
2. **Damage Calculation:** If it hits, roll attack dice (e.g., 1d8) + modifiers.
3. **Health Update:** Subtract damage from the player's `current_hp`.

## Responsibilities
- **Death Handling:** Checking if an entity's HP has reached 0 and flagging it for removal.
- **XP Distribution:** Calculating and awarding experience points to the `Player` upon monster defeat.
- **Combat Logs:** Generating strings like "You hit the Orc for 6 damage!" to be sent to the Renderer.

## TDD Focus
- Test that an attack with a total roll of 5 misses a target with AC 10.
- Test that damage never results in "negative" HP (clamping at 0).