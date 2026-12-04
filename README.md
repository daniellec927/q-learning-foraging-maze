# Q-Learning Foraging in a Grid Maze

A reinforcement-learning replication of the foraging experiment by **Wang et al.** A tabular Q-learning agent learns to navigate a 13×13 grid maze to reach milk (high-value) and water (low-value) rewards. I then test how the agent responds when reward values change and when its "hippocampal" location information is removed, mirroring the rat experiments.

*UCLA course project (computational cognitive science).*

## Experiments

Each replication version runs the same three experiments as the original study:

1. **Acquisition:** the agent learns the route to the milk reward.
2. **Incentive learning:** does the agent keep choosing milk when all rewards are made equal?
3. **Revaluation:** water becomes more valuable (10 vs. 1). Can the agent switch, and what happens when its location input is blinded (simulated hippocampal inactivation)?

| Version | Setup | Experiments run |
|---|---|---|
| 1 | Separate mazes, fixed start, fixed choice point | 1–3 |
| 2 | Combined maze, fixed start, fixed choice point | 1–3 |
| 3 | Random starting points | 1–2 |
| 4 | Random starting points and random choice points | 1–3 |

## Tech stack

Python · Gymnasium · MiniGrid · NumPy · matplotlib · seaborn

## Run it

```bash
pip install -r requirements.txt
jupyter notebook q_learning_foraging_maze.ipynb
```

The notebook installs MiniGrid and writes its helper modules (`constants.py`, `maze_env.py`) itself.
