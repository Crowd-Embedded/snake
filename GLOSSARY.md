# Snake

The game of a **Snake** that grows by eating **Apple**s on a finite **Board**, played in a browser.

## Language

**Board**:
The finite field of square cells the **Snake** moves across. Its edges are lethal.
_Avoid_: Grid, field, map, arena

**Snake**:
The player-controlled creature occupying a contiguous chain of **Segment**s on the **Board**, headed by the **Head**.
_Avoid_: Worm, player

**Segment**:
One occupied cell of the **Snake**'s body; the **Head** is the leading **Segment**.
_Avoid_: Body part, block, tile

**Head**:
The leading **Segment** of the **Snake**, the one that enters new cells and decides collisions.
_Avoid_: Front, tip, mouth

**Apple**:
The single collectible on the **Board**; eating one grows the **Snake** and raises the **Score**.
_Avoid_: Food, pellet, fruit, dot, coin

**Tick**:
One discrete advance of the simulation, in which the **Snake** moves one cell.
_Avoid_: Frame, step, turn (reserved for a direction change)

**Turn**:
A change of the **Snake**'s direction, queued by the player and applied on a **Tick**.
_Avoid_: Move, rotate, input

**Run**:
One playthrough, from the first **Tick** to **Game Over** or **Won**.
_Avoid_: Game, round, session, attempt

**Score**:
A **Run**'s standing, rising by one fixed increment per **Apple** eaten.
_Avoid_: Points, count, tally

**Game Over**:
An end of a **Run**, caused by the **Snake** hitting the **Board** edge or its own **Segment**.
_Avoid_: Loss, death, crash

**Won**:
The end of a **Run** in which the **Snake** fills the entire **Board**, leaving no cell for the next **Apple**.
_Avoid_: Victory, complete, perfect game
