# Snakes and Ladders (Testing a Provided Engine)

In the previous assignments you *built* systems. This time you will **complete and test** one. Writing good tests — choosing scenarios that pin down behavior, controlling non-determinism, and catching bugs before they ship — is one of the most valuable skills in software engineering, so this assignment is built around it.

You are given a **reference implementation** of a Snakes and Ladders engine, complete except for a set of clearly marked stub methods spread across the `Board`, `Snake` / `Ladder`, `Player`, and `GameEngine` classes. Your job has two halves:

1. **Complete the stubs** — small, well-specified methods the engine depends on.
2. **Write a thorough JUnit test suite** that proves the engine obeys every rule below.

You do **not** need to design the architecture from scratch — the class structure, immutability scheme, the Singleton dice, the turn loop, and the file I/O are all provided. Read the provided code carefully before you start; understanding how the pieces fit together is part of the exercise.

## Part 1: The Game and Its Rules

The provided engine models the classic board game. You must understand these rules precisely, because both your implementation and your tests depend on them.

You may assume that inputs and board configurations are valid except where the assignment explicitly requires validation. In particular, the `Snake` and `Ladder` constructors must reject invalid directions and equal endpoints as described in Part 2.

* **Board:** Cells `1..size` (typically 100). Some cells are the `start` of a `Snake` (you slide *down*: `start > end`) or a `Ladder` (you climb *up*: `start < end`).
* **Players:** At least 2, taking turns in list order, cycling back to the first after the last. Every player starts at position `0` ("off the board"); the first roll moves them to `roll_value`.
* **Movement:** On a turn, the current player rolls the dice and advances by the rolled value. If they land on the `start` of a snake or ladder, they move immediately to its `end`. **Apply at most one snake or ladder per roll.** For example, if a ladder leads from 5 to 20 and a snake starts at 20, landing on 5 ends the move at 20.
* **Winning:** A player must land **exactly** on the final cell to win. A roll that would overshoot the final cell leaves their position **unchanged** (an *overshoot*).
* **Extra turn:** Rolling a 6 grants an immediate extra turn — even if the player was transported by a snake or ladder. **But** if the roll resulted in an overshoot, the turn ends with no extra turn.
* **Snapshots:** At the end of every turn (overshoots and extra turns included), the engine records an immutable `TurnSnapshot` of the moment.

### The provided classes

Read these before writing anything. Items marked **(stub)** are the ones you must implement in Part 2; everything else is provided and working.

* `BoardEntity` (abstract) with `Snake` and `Ladder` subclasses — immutable `start` / `end`. **Constructor validation is a (stub).**
* `Board` — immutable; extends the provided `AbstractBoard` (which supplies `getSize()`); `getDestination(int cell)` is a **(stub)**.
* `Player` — immutable; extends the provided `AbstractPlayer`, which supplies `getName()` / `getPosition()`. Your `Player` file holds only its constructor and the `moveTo(int)` **(stub)**.
* `Dice` interface with `RandomDice` (Singleton, `getInstance()`) and `RiggedDice` (constructed from an `int[]`, cycles through it). **`RiggedDice` is your primary testing tool** — it makes the game deterministic. Both are provided.
* `TurnSnapshot` — immutable; `getName()`, `getRolled()`, `getPlayers()` (unmodifiable). Provided.
* `GameEngine` — extends the provided `AbstractGameEngine`, which supplies the turn loop (`playTurn()`), `isGameOver()`, `getWinner()`, `getCurrentPlayer()`, `getHistory()`, and `saveHistory(String)`. You implement `isOvershoot(int, int)`, `applyRoll(int, int)`, and `isWinningPosition(int)` **(stubs)**.
* The provided base classes `AbstractBoard`, `AbstractPlayer`, and `AbstractGameEngine` hold the supplied functionality; your `Board` / `Player` / `GameEngine` extend them and fill in only the Part 2 stubs. Do not modify the bases.
* Board configuration loading (`board.txt`) and `saveHistory` output are provided and working.
* `GameFactory` (provided) — static factory methods `board(...)`, `snake(...)`, `ladder(...)`, `player(...)`, `engine(...)` that build the stub-backed types. They return the shared base types, so use `var` for the results. **Your tests must create these objects through `GameFactory`** (see Part 3).

## Part 2: Complete the Engine (Implement the Stubs)

The provided code compiles, but the methods below are left as stubs whose bodies return placeholder values. The engine's `playTurn()` loop (provided) calls into them, so the game does not behave correctly until they are implemented. Most are **pure** functions — ideal unit-testing targets — and the two entity constructors are about validation.

### `Board`

```java
public int getDestination(int cell)
```

Return the destination after applying any `Snake` or `Ladder` whose `start` equals `cell`. If no entity starts at `cell`, return `cell` unchanged.

### `Snake` & `Ladder` (validation)

```java
public Snake(int start, int end)    // throw IllegalArgumentException if start <= end (you slide DOWN)
public Ladder(int start, int end)   // throw IllegalArgumentException if start >= end (you climb UP)
```

### `Player`

```java
public Player moveTo(int newPosition)
```

Return a **new** `Player` instance with the updated position. The original instance must remain unchanged (immutability / structural sharing).

### `GameEngine`

```java
public boolean isOvershoot(int currentPosition, int rollValue)
```

Return `true` iff `currentPosition + rollValue` is past the final cell (i.e. `> size`).

```java
public int applyRoll(int currentPosition, int rollValue)
```

If `isOvershoot(currentPosition, rollValue)`, return `currentPosition` unchanged. Otherwise return `getDestination(currentPosition + rollValue)` (apply snake/ladder transport). This method must **not** touch turn order, snapshots, or the winner.

```java
public boolean isWinningPosition(int position)
```

Return `true` iff `position` is the board's final cell.

### How turns work

While the game is active, **each call to `playTurn()` rolls the dice once and records one snapshot**. On an overshoot, the player stays in place. Otherwise, the engine calls `applyRoll`, `moveTo`, and `isWinningPosition` in that order.

An extra turn means the same player rolls on the **next call** to `playTurn()`. For example, Alice and Bob start on an empty 100-cell board with `new RiggedDice(new int[]{6, 3, 4})`.

| Call to `playTurn()` | Player | Roll | Position after the roll | Next player |
| --- | --- | --- | --- | --- |
| 1 | Alice | 6 | 6 | Alice |
| 2 | Alice | 3 | 9 | Bob |
| 3 | Bob | 4 | 4 | Alice |

## Part 3: Write the Test Suite

Write a JUnit test suite (`GameEngineTest`, plus any other test classes you need) that verifies the engine against every rule in Part 1. Use `RiggedDice` to script exact dice sequences so each scenario is deterministic and repeatable.

**Cover all 15 numbered requirements below**, including every scenario listed within each one. There is no fixed number of test methods. You may split a requirement across several methods or cover related scenarios in one method.

### Getting started with JUnit 5

The project includes JUnit Jupiter 5.14.0. To try your first test, add the imports at the top of `test/GameEngineTest.java` and the method inside the existing class.

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertEquals;

class GameEngineTest {
    @Test
    void newPlayerStartsAtZero() {
        var player = GameFactory.player("Alice");
        assertEquals(0, player.getPosition());
    }
}
```

`@Test` tells JUnit to run the method. `assertEquals(expected, actual)` checks that the player's position matches the expected value of `0`. This example works even before you complete the stubs.

From the project root, run `ant test` with JDK 27. Open `build/test-reports/html/junit-noframes.html` in your browser. Check that your tests ran and that there are zero failures and errors. If an assertion fails, compare the expected and actual values in the failure message.

### Creating objects in your tests

**Required — construct stub-backed objects via `GameFactory`, not `new`.** Anywhere your tests would create a `Board`, `Snake`, `Ladder`, `Player`, or `GameEngine`, call the provided factory instead:

```java
var board = GameFactory.board(100, List.of(GameFactory.ladder(5, 45), GameFactory.snake(99, 2)));
var alice = GameFactory.player("Alice");
var engine = GameFactory.engine(board, List.of(alice, GameFactory.player("Bob")), new RiggedDice(new int[]{3}));
```

Constructing through `GameFactory` is **required**. The test-quality portion of the grade runs your suite against a reference implementation that `GameFactory` chooses for you; a test that builds the stub-backed types directly with `new` (e.g. `new GameEngine(...)`) is permanently bound to your own classes, so it is **not exercised during test-quality grading and earns no credit there**. `RiggedDice` is provided as-is, so you may construct it directly with `new`.

### Required test coverage

**Unit tests** — test your Part 2 methods directly, across their edge cases:

1. `Board.getDestination` — a cell with a snake, a cell with a ladder, and a cell with neither.
2. `Snake` / `Ladder` constructors — valid arguments succeed; invalid arguments (`start <= end` for a snake, `start >= end` for a ladder) throw `IllegalArgumentException`.
3. `Player.moveTo` — returns a new instance at the new position, and the original instance is unchanged.
4. `GameEngine.isOvershoot` — boundary values: a roll landing exactly on the final cell is **not** an overshoot; a roll one past it **is**.
5. `GameEngine.applyRoll` — plain move, move onto a snake/ladder (transport applied), exact-final-cell move, and an overshooting move (position unchanged).
6. `GameEngine.isWinningPosition` — the final cell is winning; other cells are not.

**Integration tests** — drive full turns through `playTurn()` with a `RiggedDice`:

7. **Plain movement** — a roll with no snake/ladder advances the player by exactly the rolled value.
8. **Ladder** — landing on a ladder's `start` transports the player to its `end`.
9. **Snake** — landing on a snake's `start` transports the player to its `end`.
10. **Overshoot** — a roll past the final cell leaves the position unchanged, the turn ends, and a snapshot is still recorded.
11. **Exact win** — when a player lands exactly on the final cell, `isGameOver()` returns `true` and `getWinner()` returns that player.
12. **Extra turn on 6** — rolling a 6 lets the same player roll again before the next player.
13. **No extra turn on an overshooting 6** — a 6 that overshoots ends the turn with no extra roll.
14. **Transport + extra turn** — a 6 that lands the player on a snake/ladder both transports the player *and* grants the extra turn.
15. **Snapshot correctness** — `getName()`, `getRolled()`, and `getPlayers()` positions match the turn that just happened, and `getPlayers()` rejects mutation.

**Test quality counts.** Your suite is graded on how thoroughly and precisely it verifies the rules above — aim to assert the exact expected behavior for each scenario, not merely that the code runs without error.

## Ground Rules

* Implement **only** the Part 2 stubs. Do not change their signatures, and do not modify the provided engine, dice, snapshots, or I/O.
* Submit only your completed stub files, your tests, and the sample `board.txt` used in your tests.

## What to Submit

Submit a single file named **`Assignment6.zip`** through the Submit system. Place `board.txt`, `src/`, and `test/` directly at the root of the ZIP.

```text
Assignment6.zip
├── board.txt
├── src/
│   ├── Board.java
│   ├── GameEngine.java
│   ├── Ladder.java
│   ├── Player.java
│   └── Snake.java
└── test/
    └── GameEngineTest.java
```

* `board.txt` must be the sample board you used in your tests.
* `src/` must contain exactly the five files shown above, with the Part 2 stubs completed.
* `test/` must contain your completed `GameEngineTest.java` and any additional `.java` files you used for your test suite, such as `BoardTest.java` or `PlayerTest.java`. Omit unused, empty test classes.

Do not include the other provided source files, compiled `.class` files, libraries, build files, IDE settings, or an enclosing project directory.
