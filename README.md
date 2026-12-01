# Reinforcement Learning for Decision-Making in FrozenLake

Comparitive evaluation of Q-learning,SARSA,DQN and value Iteration for Sequential decision--making

## Project Overview

This academic case study presents a comparative evaluation of four reinforcement learning approaches using the FrozenLake-v1 environment.

The objective was to investigate how different learning and planning algorithms perform in a stochastic environment involving sequential decision-making.

## Problem Statement

The agent must navigate a 4×4 FrozenLake grid from the starting position to the goal while avoiding holes.

Due to slippery transitions, the actual movement may differ from the selected action.

The objective is to learn a policy that maximizes expected cumulative reward and the probability of reaching the goal.

## Environment

- Environment: FrozenLake-v1
- Grid: 4×4
- States: 16
- Actions: 4
- Slippery dynamics: Enabled
- Evaluation episodes: 1,000 per policy
- Maximum episode length: 100 steps

## Algorithms Implemented

1. Q-Learning
2. SARSA
3. Deep Q-Network (DQN)
4. Value Iteration

## Experimental Setup

- Q-Learning: 20,000 training episodes
- SARSA: 20,000 training episodes
- DQN: 50,000 environment timesteps
- Value Iteration: Model-based planning using transition probabilities
- Evaluation: 1,000 common evaluation seeds

## Evaluation Metrics

- Mean reward
- Success rate
- Mean episode length
- Hole-failure rate
- Timeout rate
- Training or planning time

## Key Findings

| Algorithm | Observed Success Rate |
|---|---:|
| Q-Learning | 74.3% |
| SARSA | 73.8% |
| DQN | 73.4% |
| Value Iteration | 73.4% |

## Important Observations

- Q-Learning achieved the highest observed success rate of 74.3%.
- SARSA recorded the shortest mean episode length of 42.24 steps.
- SARSA also recorded the lowest timeout rate of 6.4%.
- DQN and Value Iteration recorded the lowest hole-failure rate of 14.9%.
- Value Iteration completed planning in approximately 0.0737 seconds.

## Key Takeaway

No single algorithm dominated every evaluation metric.

The results demonstrate the importance of selecting reinforcement learning approaches according to the environment, decision-making objective and performance requirements.

## Real-World Applications

The concepts explored in this study provide a foundation for potential applications such as:

- Autonomous navigation
- Warehouse robot path planning
- Intelligent transportation systems
- Sequential decision-making
- Resource allocation

These applications require additional development and validation beyond the FrozenLake simulation.

## Limitations

- Experiments were conducted in one small grid environment.
- Only one saved training configuration was evaluated.
- Performance in larger real-world environments was not established.
- Evaluation confidence intervals were approximate.

## Future Enhancements

- Test in larger and more complex environments.
- Explore additional RL algorithms.
- Investigate continuous action spaces.
- Evaluate performance under different environmental conditions.
- Extend the approach to practical navigation simulations.

## Technologies Used

Python | Gymnasium | Stable-Baselines3 | NumPy | Pandas | Matplotlib

## Academic Project

M.Sc. Data Science  
SASTRA Deemed University
