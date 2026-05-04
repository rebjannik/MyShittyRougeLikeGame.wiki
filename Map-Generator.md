# Module: map_gen

This module is responsible for the procedural generation of the game world. It transforms a blank `Map` struct into a playable environment.

## Primary Algorithm: Drunkard's Walk
To create "Cave-like" structures, we use a Random Walk algorithm:
1. **Start:** Pick a random point on the grid.
2. **Step:** Move in a random cardinal direction (North, South, East, West).
3. **Carve:** Change the `TileType` at that point to `Floor`.
4. **Repeat:** Continue until a specific percentage of the map (e.g., 40%) is cleared.

## Responsibilities
- **Boundary Validation:** Ensuring the outer edges of the map remain `Wall` tiles.
- **Connectivity:** Verifying that the player and the exit are not separated by unreachable walls.
- **Entity Placement:** Determining valid "Floor" coordinates for spawning monsters and chests.

## TDD Focus
- Test that the generator never carves outside the `Map` width/height.
- Test that at least X number of tiles are converted to `Floor`.