# Leeds Beckett University — Optimisation Lecture

Project repository for the 3-hour workshop **"Primer for Memory-Aware Programming & Object Pooling in UE5"**, delivered to undergraduate Game Design students at Leeds Beckett University.

![Bullet Hell Arena Gameplay](gameplay.png)

## The Lecture

*Primer for Memory-Aware Programming & Object Pooling in UE5*

The talk walks through how everyday operations — `SpawnActor` / `DestroyActor` — drive memory fragmentation and garbage-collection hitches, why cache locality matters in the game loop, and how object pooling eliminates those costs. It closes with a live exercise: refactoring a naive enemy spawner into a pooled one.

**Talk slides:** [`slides.pdf`](slides.pdf)

**No C++ required — the entire project is built in Blueprints.**

## The Project — Bullet Hell Arena

A small, self-contained top-down arena (Vampire Survivors-style):

- Enemies swarm toward the player, wave after wave
- Player fires missiles continuously
- Simple mechanics — the interesting part is what happens underneath

The same scenario is implemented twice, side by side, so the difference in behaviour is visible:

| | **Naive** | **Pooled** |
|--|--|--|
| Enemies | Spawned fresh on every wave | Recycled from a pre-allocated pool |
| Missiles | Created & destroyed on every shot | Reused silently |
| Memory | Fragmentation + GC hitches | Stable, cache-friendly layout |

- `Content/Maps/BaseMap` — the naive implementation (`BP_EnemySpawner` spawns fresh enemies)
- `Content/Maps/ObjectPoolingMap` — the pooled implementation (`BP_EnemySpawner_WithPooling` + `BPC_ObjectPool` + `BPI_Poolable`)

The default project map is the **pooled** version (`ObjectPoolingMap`), so the project opens smoothly out of the box. The naive version stays in the repo as the starting point for the exercise.

## Project Structure

```
OptimisationLecture.uproject   # UE 5.8 project
slides.pdf                     # Talk slides
gameplay.png                   # Gameplay screenshot
Content/
  Maps/                        # BaseMap (naive) & ObjectPoolingMap (pooled)
  Blueprints/BaseMap/          # BP_Player, BP_Missile, BP_EnemySpawner, BP_Enemy
  Blueprints/ObjectPoolingMap/ # Pooled variants:
                               #   BP_EnemySpawner_WithPooling, BP_Enemy_WithPoolable,
                               #   BP_Missile_WithPoolable, BPC_ObjectPool, BPI_Poolable, ...
  Blueprints/Input/            # Input mapping context & action assets
  Props/                       # Missile mesh & material
  Environment/                 # Floor, grid & props meshes/materials
  Characters/                  # Player & enemy character meshes/materials
Config/                        # Project & engine configuration
```

## Getting Started

**Requirements:** Unreal Engine **5.8** (as per `OptimisationLecture.uproject`)

1. Clone this repository
2. Open `OptimisationLecture.uproject` in the Unreal Editor
3. Let the editor build/cook the project
4. Press **Play** — the default map is `ObjectPoolingMap` (the pooled version)

To see the naive version, open `Content/Maps/BaseMap` instead — same scene, actors spawned fresh every wave, and watch the *Game* row in `stat unit` spiking and the FPS dip.

## The Exercise (used in the workshop)

Starting point: `BP_EnemySpawner` in `BaseMap` — naive, no pool.

Goal: refactor it into a pooled one with `BPC_ObjectPool`.

1. Add a `BPC_ObjectPool` component to `BP_EnemySpawner` (rename it `EnemyPool`)
2. Call `InitializePool(Owner, ActorClass, MaxSpawnCount)` at BeginPlay
3. Replace `SpawnActor` with `GetFromPool` in `SpawnEnemy`
4. Confirm `OnReturnToPool` fires on the pooled enemy

Full step-by-step walkthrough (with expected wiring) is in the talk slides (`slides.pdf`).

## Concepts Covered

- Frame budget and the Game/Draw/GPU threads (`stat unit`)
- Memory hierarchy: cache → RAM → disk; spatial locality and cache lines
- Why `SpawnActor` is expensive — heap allocation, construction, fragmentation, and GC hitches
- The object pooling pattern — pre-allocate, reuse, return
- Interface-based design (`BPI_Poolable`) so one pool works for any actor type
- Where this pattern transfers — data-oriented design, Unity `ObjectPool<T>`, Godot, custom engines
