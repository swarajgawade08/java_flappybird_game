Flappy Bird Clone Using Java Swing

Abstract

This project implements a desktop clone of the Flappy Bird arcade game using Java's Swing and AWT graphics libraries. The game features real-time physics-based bird movement, procedurally generated scrolling pipe obstacles, axis-aligned bounding box (AABB) collision detection, and a fixed-timestep game loop driven by `javax.swing.Timer`. The implementation demonstrates fundamental 2D game-development concepts — frame-based rendering, gravity simulation, object pooling via dynamic lists, and event-driven input handling — within a single-window Swing application.

Index Terms — Java, Swing, AWT, Game Loop, 2D Game Development, Collision Detection, Event-Driven Programming

---
I. Introduction

Flappy Bird is a side-scrolling arcade game in which a player-controlled bird must navigate through a series of gaps between scrolling pipes by timing periodic upward impulses against constant downward gravity. Despite its simple mechanics, the game requires the simultaneous handling of continuous physics simulation, dynamic obstacle generation, real-time rendering, and precise collision detection — making it a practical exercise in game-loop architecture.

This project recreates the game using Java Swing, leveraging `JPanel` for custom rendering, `javax.swing.Timer` for periodic game updates, and `KeyListener` for player input, without any external game-engine dependencies.

II. Related Work

The implementation follows the canonical structure of timer-driven 2D games in Java Swing, in which a fixed-interval `Timer` callback advances game state and triggers a repaint, analogous to the update-render loop pattern used in most real-time game engines, adapted here to Swing's single-threaded event-dispatch model.

III. System Architecture

A. Game Loop and Rendering

The core game loop is driven by a `javax.swing.Timer` configured at approximately 60 frames per second (`1000 / 60` ms interval). On each tick, the loop performs two operations:

1. `move()` — advances bird and pipe positions and evaluates collisions.
2. `repaint()` — triggers `paintComponent`, which redraws the background, bird, pipes, and score.

A second, independent `Timer` (`placePipeTimer`) fires every 1,500 ms to spawn a new pair of pipes, decoupling obstacle generation from the rendering/physics cycle.

B. Bird Physics

The bird is represented by an inner `Bird` class holding position, dimensions (34×24 px), and sprite image. Vertical motion is governed by simple discrete-time physics:

```
velocityY += gravity        // gravity = 1, applied every frame
bird.y    += velocityY
```

Pressing the spacebar applies an upward impulse (`velocityY = -10`), producing the game's characteristic "flap" motion. The bird's vertical position is clamped at the top of the screen (`y >= 0`); falling past the bottom of the board (`y > boardHeight`) ends the game.

C. Pipe Generation and Movement

Pipes are represented by an inner `Pipe` class and stored in a dynamically growing `ArrayList<Pipe>`. Each invocation of `placePipes()` creates a top/bottom pipe pair with a randomized vertical offset (via `Math.random()`) and a fixed opening height of `boardHeight / 4` (160 px), ensuring varied but consistently passable gaps. All pipes move leftward at a constant horizontal velocity (`velocityX = -4`), simulating the bird's forward motion through a static-camera scrolling effect.
D. Collision Detection and Scoring

Collision between the bird and any pipe is determined using standard AABB (axis-aligned bounding box) intersection testing:

```
collision(A, B) = (A.x < B.x + B.width)  AND
                   (A.x + A.width > B.x) AND
                   (A.y < B.y + B.height) AND
                   (A.y + A.height > B.y)
```

A collision with any pipe, or the bird falling below the board, sets the `gameOver` flag and halts both timers. The score is incremented each time the bird's x-position passes a pipe's right edge, tracked independently per pipe object via a `passed` boolean flag, and is scaled by a constant display factor before being rendered to the screen.

IV. Implementation

A. Technology Stack

| Component            | Technology                  |
|------------------------|------------------------------|
| Windowing / UI         | Java Swing (`JFrame`, `JPanel`) |
| Graphics rendering      | Java AWT (`Graphics`, `Image`) |
| Game loop / scheduling   | `javax.swing.Timer`           |
| Input handling           | `KeyListener`                  |
| Asset loading             | `ImageIcon`                     |

B. Project Structure

```
├── App.java                  # Entry point: creates the JFrame and embeds the game panel
├── FlappyBird.java             # Core game logic: rendering, physics, collision, scoring, input
├── FlappyBird.class               # Compiled bytecode
├── FlappyBird$Bird.class            # Compiled inner class (Bird)
├── FlappyBird$Pipe.class            # Compiled inner class (Pipe)
└── FlappyBird$1.class               # Compiled anonymous Timer listener
```

C. Required Assets

The game expects four PNG sprites — background, bird, top pipe, and bottom pipe — loaded via absolute file paths defined in `FlappyBird.java`. These paths must be updated to point to valid image locations on the machine running the build before the game will launch successfully.

D. Compilation and Usage

```bash
javac App.java FlappyBird.java
java App
```

Controls: Press Space to flap upward; press Space again after a game-over to restart.

V. Results

The implemented game exhibits the expected Flappy Bird behavior: the bird falls under constant gravity, rises sharply on each spacebar press, and pipes scroll continuously from right to left at fixed intervals with randomized vertical placement. Collision detection reliably halts gameplay on contact with a pipe or the ground/ceiling boundary, and the spacebar-driven restart correctly resets bird position, velocity, pipe list, and score.

VI. Conclusion and Future Work

This project demonstrates that a complete, responsive 2D arcade game can be built entirely on Java Swing's native timer and painting facilities without external game-engine libraries. Potential improvements include:

- Loading image assets via classpath-relative resources (`getResource()`) instead of hardcoded absolute file paths, for portability across machines
- Reconciling the score-increment and score-display scaling logic for consistency
- Adding sound effects and a persistent high-score file
- Refactoring `Bird` and `Pipe` into top-level classes for reuse and testability
- Replacing the dual program entry points (`App.main` and `FlappyBird.main`) with a single launcher

