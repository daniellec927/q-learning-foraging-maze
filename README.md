# Q-Learning Foraging in a Grid Maze

A reinforcement-learning study that replicates the foraging experiment of **Wang et al.**
A tabular **Q-learning** agent learns to navigate a 13×13 grid maze and collect milk and
water rewards, exploring how reward value and maze structure shape the agent's foraging
behavior.

## Overview

The environment is built on **MiniGrid / Gymnasium** as a custom `CornerMazeEnv`. Doors
and reward locations are defined on a 13×13 grid, with milk (higher value) and water
(lower value) rewards placed in opposite corners.

The notebook covers:

- **Environment** — a custom MiniGrid maze with configurable reward values and start positions.
- **Agent** — a tabular Q-learning agent (with room to swap in other learning models).
- **Experiments** — several replication variants: separate mazes, fixed vs. randomized
  starting points, and choice-point decisions.
- **Analysis** — learned Q-tables, trajectory animations, and behavioral plots.

## Tech stack

Python · Gymnasium · MiniGrid · NumPy · matplotlib · seaborn

## Getting started

```bash
pip install -r requirements.txt
jupyter notebook q_learning_foraging_maze.ipynb
```

The notebook installs MiniGrid and writes its helper modules (`constants.py`,
`maze_env.py`) itself, so no additional setup is required.
