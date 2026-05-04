# Module: Renderer

The `Renderer` is a "read-only" system. It examines the current `Game` state and renders it to the terminal screen.

## The Draw Stack
1. **Clear Screen:** Wipe the previous frame.
2. **Draw Map:** Iterate through `Map.tiles`.
3. **Draw Entities:** Iterate through `Game.entities` and draw their glyphs over the map tiles.
4. **Draw Player:** Draw the `@` symbol at the player's coordinates.
5. **Draw UI:** Print the HUD (Health, XP, Level) and the combat log.

## Responsibilities
- **Coordinate Translation:** Converting 1D map indices back to 2D terminal coordinates.
- **Performance:** Only re-drawing the screen when the `Game` state actually changes (Turn-based rendering).

## TDD Focus
- Since rendering is visual, TDD here focuses on the **String Buffer**. Test that the "Map String" contains the correct number of characters for a given map size.