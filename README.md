# Flip 7 Reinforcement Learning Agent

## What is Flip 7?

- Flip 7 is a push-your-luck card game. Each turn, you decide whether to keep your points or risk them for another card.
- The game ends after a round in which someone reaches 200 points. The highest total wins.

## How to play

- Each player starts with one face-up card. On your turn, **hit** to draw another card or **stay** to keep your round points and stop drawing.
- **Number cards** range from 0 to 12. There is one zero, one 1, two 2s, and so on up to twelve 12s. Higher numbers are more common.
- **Bust** by drawing a number you already have. You score zero for the round unless you have a Second Chance.
- **Action cards** can force an active player to stay (Freeze), make them draw three cards (Flip Three), or protect them from one duplicate (Second Chance).
- **Scoring** starts with the sum of your number cards. Apply the x2 modifier first, then add any bonus points from other modifiers.
- **Flip 7** by collecting seven different number cards. You earn 15 extra points and immediately end the round for everyone.
- Otherwise, the round ends when no active players remain. Add each player's round points to their total.

## Problem

- Can an agent learn when to hit or stay and which player to target with an action card to maximize its chances of winning?
- Luck affects every draw. With feedback only at the end of the game, how can the agent learn which earlier decisions helped it win?

## Approach

- Train a **Double Deep Q-Network (Double DQN)** to estimate the value of each legal move from visible cards and scores.
- Have the agent play against earlier versions of itself, earning +1 for a win and -1 for a loss.
- Track its win rate against opponents it never faced during training.

## Why Double DQN?

- When calculating a training target, standard DQN uses the target network to both pick the best next move and estimate its value. Picking the highest estimate can favor moves the network scored too generously.
- Double DQN uses the online network to pick the move and the target network to evaluate it. This helps reduce overestimation without adding another network.

## How the agent learns

| Component | Flip 7 Double DQN |
| --- | --- |
| Input | Game state observed by the agent |
| Output | A Q-value for each possible action |
| Target | Bellman learning target |
| Loss | Error between the chosen action's predicted Q-value and its target |
| Backpropagation | Calculates gradients of the loss |
| Optimizer | Uses the gradients to update network weights |
| Objective | Maximize expected game reward |
