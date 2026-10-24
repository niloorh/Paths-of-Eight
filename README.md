# Puzzle Maze Game

A Unity-based puzzle maze game developed as a course project for **Game Design & Development**. The player navigates a 3D maze, manages a score-based progression system, encounters special maze mechanics, and solves a collection of puzzles to unlock routes and reach the exit.

## Overview

The game combines maze navigation with puzzle solving and route planning. Progress is influenced not only by reaching the exit, but also by how efficiently the player moves through the maze and how successfully the embedded challenges are solved.

Several maze cells contain puzzle walls that block alternative routes. Solving the corresponding puzzle removes the obstacle and allows the player to continue through that path.

## Gameplay Features

- **3D maze navigation** with a tile-based layout
- **Puzzle-gated paths** that unlock after successful solutions
- **Eight implemented puzzle challenges** with different styles of reasoning
- **Score-based progression** that rewards efficient navigation and successful puzzle solving
- **Visited-tile penalties**, where repeatedly entering the same tile changes its state and increases the score penalty
- **Fog area mechanics** with limited movement and restricted visibility
- **Teleportation points** connecting different parts of the maze
- **Persistent gameplay state** across puzzle and maze scenes
- **Final score and rank system** displayed when the player reaches the exit

## Puzzle Design

The maze includes multiple puzzle styles intended to vary the type of reasoning required during play. Implemented challenges include:

- Pattern recognition
- Substitution-cipher decoding
- Code and number reversal
- Logic puzzles
- Matchstick reasoning
- Riddles
- Deductive hat puzzles
- A multi-stage three-riddle challenge

Each puzzle is integrated into the maze as part of progression rather than presented as a completely separate game mode.

## Scoring System

The player begins with a base score that changes throughout the game.

- Moving through the maze reduces the score.
- Revisiting normal tiles causes additional penalties.
- Correct puzzle solutions reward the player.
- Incorrect puzzle attempts reduce the score.
- Reaching the end of the maze grants an additional completion bonus.
- The final result is converted into a rank based on the player's total score.

This system encourages the player to balance exploration, puzzle solving, and efficient route selection.

## Maze Mechanics

### Revisited Tiles

Normal maze tiles track how often they have been entered. Repeated visits change their state and increase the movement penalty, discouraging inefficient backtracking.

### Fog Area

A section of the maze is hidden by fog and follows different movement rules. The player can move only a limited distance inside the area before being returned if a valid route is not found.

### Teleportation

Paired teleport points move the player between different areas of the maze. Additional checks prevent repeated trigger activation and teleport loops.

### Puzzle Walls

Certain walls act as puzzle entrances. When the player reaches one of them, the corresponding puzzle scene is loaded. Successfully solving the puzzle removes that obstacle from future navigation.

## Technical Implementation

The project was built with **Unity** and **C#**.

Key implementation elements include:

- A central `GameManager` for player position, score, maze state, fog state, and end-game handling
- `PlayerPrefs` for preserving state while moving between the maze and puzzle scenes
- Trigger-based puzzle walls and teleportation
- Separate logic for normal tiles and fog-region behavior
- Scene-based puzzle implementation
- Main-menu initialization to reset saved gameplay state before a new run
- Final score calculation and rank display
