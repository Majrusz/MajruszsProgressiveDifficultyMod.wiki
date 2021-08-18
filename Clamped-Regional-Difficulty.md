***

This mod is based on the [Clamped Regional Difficulty](https://minecraft.fandom.com/wiki/Difficulty) from Minecraft with a few minor changes.\
In general Clamped Regional Difficulty is a value between 0.0 and 1.0, which depends on:
- time spent on a chunk
- total daytime in the world
- moon phase
- and game difficulty (peaceful, easy, etc.)

All features in this mod also have a fifth factor that depends on the game stage.\
The game stage increases the value after all previous calculations by:
- **+0.15** on Expert Mode
- **+0.3** on Master Mode

The final value still cannot be higher than **1.0** though.

***

Certain features in mod depend on that value and scale their chances, factors, etc.\
This means that Clamped Regional Difficulty equal **0.0** makes all the chances impossible to happen and **0.5** halves the chances.

***