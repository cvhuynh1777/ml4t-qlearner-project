# Q-Learning and Dyna-Q Reinforcement Learning
CS 7646 — Machine Learning for Trading  
Georgia Institute of Technology

---

## Project Overview

This project implements a **Q-learning reinforcement learning agent** from scratch and extends it with **Dyna-Q**, a model-based planning enhancement.

The learner interacts with an environment, learns optimal actions through reward feedback, and improves convergence speed using simulated experience replay.

This project demonstrates core reinforcement learning principles without relying on external RL libraries.

---

## Learning Objectives

- Implement Q-learning (model-free reinforcement learning)
- Apply epsilon-greedy exploration with decay
- Understand the Bellman optimality update
- Extend Q-learning using Dyna-Q planning
- Compare pure learning vs model-assisted learning

---

## Q-Learning Agent

### Core Concepts

The agent learns an action-value function:

Q(s, a) = expected discounted reward for taking action a in state s

Learning occurs via the Bellman update rule:

Q(s, a) ← Q(s, a) + α [ r + γ maxₐ′ Q(s′, a′) − Q(s, a) ]

---

### Key Features

- Discrete state and action space
- Epsilon-greedy exploration policy
- Decaying exploration rate
- Configurable learning rate and discount factor
- Tabular Q-function representation

---

## Dyna-Q Extension

Dyna-Q accelerates learning by introducing **planning steps**:

- The agent stores past experiences (s, a, s′, r)
- After each real interaction, it performs simulated updates
- These hallucinated updates improve sample efficiency

This hybrid approach combines:
- Model-free learning (real experience)
- Model-based planning (simulated experience)

---

## Why This Matters

- Pure Q-learning can be slow to converge
- Dyna-Q significantly reduces training time
- The approach mirrors real-world RL systems that blend learning and planning

This project builds the foundation for later strategy-learning and trading-agent projects.

---

## Code Availability and Academic Integrity

The full implementation for this project is maintained in a **separate private repository**.

This separation is intentional and required to comply with **Georgia Tech academic integrity policies**, which prohibit public sharing of full course solutions. Sharing code privately with recruiters and employers is explicitly permitted.

This public repository focuses on:
- Algorithm design
- Learning behavior
- Reinforcement learning concepts

---

## Key Takeaways

- Reinforcement learning can be implemented from first principles
- Exploration strategy strongly impacts convergence
- Model-based planning improves learning efficiency
- Q-learning is a flexible foundation for decision-making systems

---

## Author

Christina Huynh  
M.S. Computational Data Analytics  
Georgia Institute of Technology
