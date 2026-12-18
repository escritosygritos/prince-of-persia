# Prince of Persia handoff

Continue from the playable browser build in `levels.html`. Use the supplied sprites, sounds and level maps to recreate the original game. Keep the existing artwork and discrete sprite animation. Leave sequel ideas and experimental features out of scope.

Use [Jordan Mechner’s Apple II source](https://github.com/jmechner/Prince-of-Persia-Apple-II) as the authority for gameplay. Read it alongside [his technical guide](https://www.jordanmechner.com/downloads/popsource.pdf). Trace each behavior from input through the original control routines, animation sequences, collision checks and room updates before changing it. Keep simulation coordinates separate from the drawing offsets needed for the supplied sprites. Where the prototype disagrees with the source, correct the prototype.

**Preserve one intentional exception.** When the prince jumps into a wall, he falls flat on his back, pauses, then gets back up. Keep the existing poses, placement and timing. See `wallImpact`, `hardbump` and `rise` in `levels.html` at commit `9d0f84d`. Running or sliding into a wall on foot should still produce the ordinary bump.

Start with Level 1 and work through the levels in order. The collision grids in `levels.json` were inferred from map images. Verify them against the original level data and keep the copy embedded in `levels.html` in sync. Run `python tests/level_motion.py` and `python tests/levels.py`, then play through each level without map shortcuts. Treat existing tests as regression checks, not proof of fidelity.
