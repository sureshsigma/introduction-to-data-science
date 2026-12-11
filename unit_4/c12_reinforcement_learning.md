# Chapter 12: Reinforcement Learning


## 12.1 Introduction to Reinforcement Learning


Reinforcement Learning (RL) is a type of machine learning in which an
agent learns how to make decisions by interacting with an environment.
The agent observes the current situation, takes an action, and receives
feedback from the environment in the form of a reward or penalty.

The main objective is to learn a strategy, called a policy, that
maximises the total expected reward accumulated over time. Unlike
supervised learning, reinforcement learning does not require a dataset
containing correct input-output pairs for every decision. Instead, the
agent learns through experience and feedback.

Examples include:
- A robot learning to move through a room without

colliding with obstacles. - A computer program learning to play a
game. - A traffic signal system learning to manage traffic flow. - An
energy management system learning how to balance electricity demand and
supply. - A recommendation system learning which content to display
based on user responses.

## 12.2 Basic Elements of Reinforcement Learning


### 12.2.1 Agent


The agent is the learner or decision-maker. It selects actions based on
its current information and the strategy it has learned. Examples
include a robot, a game-playing program, or an automated traffic
controller.

### 12.2.2 Environment


The environment is the system or world with which the agent interacts.
It responds to the agent’s actions and provides new observations and
rewards. In robot navigation, the room, walls, obstacles, and
destination form the environment.

### 12.2.3 State


A state represents the current situation of the environment as perceived
by the agent. It contains information relevant to selecting an action.
In a grid-navigation problem, the state may represent the current cell
occupied by the agent.

### 12.2.4 Action


An action is a decision or move selected by the agent. For a robot
moving on a grid, possible actions may include moving up, down, left, or
right.

### 12.2.5 Reward


A reward is numerical feedback received by the agent after taking an
action. It indicates how desirable the outcome is with respect to the
objective. A positive reward may be assigned for reaching a destination,
while a negative reward may be assigned for hitting an obstacle or
taking an undesirable action.

An action with a small immediate reward may still lead to a larger
future reward. Therefore, the agent considers both immediate and future
consequences.

### 12.2.6 Policy


A policy defines the agent’s behaviour. It specifies how the agent
selects an action in a given state. A policy may be deterministic or
stochastic.

A stochastic policy is commonly represented as:

$$
\pi(a \mid s)
$$

where:
- $s$ is the current state.
- $a$ is a possible action.
- $\pi(a \mid s)$ is the probability of selecting action $a$ in state $s$.

### 12.2.7 Value Function


A value function estimates how beneficial it is for the agent to be in a
particular state, considering the rewards that may be obtained in the
future.

The state-value function under policy $\pi$ is:

$$
V^\pi(s)=\mathbb{E}_\pi[G_t \mid S_t=s]
$$

where:
- $V^\pi(s)$ is the expected return when following policy $\pi$ from state $s$.
- $\mathbb{E}_\pi$ denotes the expected value under policy $\pi$.
- $G_t$ is the return from time $t$ onward.
- $S_t=s$ indicates that the current state at time $t$ is $s$.

### 12.2.8 Return and Discount Factor


The return is the total accumulated reward from a particular time onward. Future rewards are often discounted:

$$
G_t=R_{t+1}+\gamma R_{t+2}+\gamma^2 R_{t+3}+\cdots
$$

Equivalently,

$$
G_t=\sum_{k=0}^{\infty}\gamma^k R_{t+k+1}
$$

Here:
- $R_{t+k+1}$ is a future reward received after $k+1$ steps.
- $\gamma$ is the discount factor, where $0\leq\gamma\leq1$.

A value of $\gamma$ close to zero gives more importance to immediate rewards, while a value closer to one gives greater importance to future rewards.

## 12.3 How Reinforcement Learning Works


The agent and environment interact repeatedly:

1. The agent observes the current state.
2. The agent selects an action according to its policy.
3. The environment changes in response to the action.
4. The agent receives a reward and observes the next state.
5. The agent uses this experience to improve its policy or value
    estimates.
6. The process continues until the task ends or the interaction is
    stopped.

The interaction can be represented as:

$$
S_t \rightarrow A_t \rightarrow (R_{t+1}, S_{t+1})
$$

where:
- $S_t$ is the current state.
- $A_t$ is the selected action.
- $R_{t+1}$ is the reward received after taking the action.
- $S_{t+1}$ is the next state.

## 12.4 Reward Maximization


The central objective is to find a policy that maximises the expected
return:

The optimal policy is the policy that maximises the expected return:

$$
\pi^*=\arg\max_{\pi}\mathbb{E}_{\pi}[G_t]
$$

where:
- $\pi^*$ is the optimal policy.
- $\arg\max_{\pi}$ represents the policy that gives the maximum expected return.
- $\mathbb{E}_{\pi}$ denotes the expected value under policy $\pi$.
- $G_t$ is the return from time $t$ onward.

The agent does not simply maximise the immediate reward. It aims to
maximise the total expected reward over time. An action that produces a
small immediate reward may be preferred if it leads to better future
outcomes.

For example, a robot may temporarily move away from its destination to
avoid an obstacle. This action may help it reach the destination safely.

## 12.5 Exploration and Exploitation


### 12.5.1 Exploration


Exploration means trying different actions to discover their possible
outcomes and rewards. An agent needs exploration because it may not
initially know which actions are most beneficial.

### 12.5.2 Exploitation


Exploitation means selecting the action that currently appears to
provide the highest expected reward based on the agent’s existing
knowledge.

### 12.5.3 Exploration-Exploitation Trade-off


Excessive exploration may waste time testing actions that are already
known to be less useful. Excessive exploitation may prevent the agent
from discovering better actions. A successful learning strategy balances
both activities.

One simple approach is the epsilon-greedy strategy:

- With probability $\epsilon$, the agent selects a random action (exploration).
- With probability $1-\epsilon$, the agent selects the action with the highest estimated value (exploitation).

Here, $\epsilon$ controls the probability of exploration, while $1-\epsilon$ represents the probability of exploitation.

The parameter ϵ controls the amount of exploration.

## 12.6 Markov Decision Process

Many reinforcement learning problems are modelled as a Markov Decision Process (MDP). An MDP is commonly defined by the tuple:

$$
(S,A,P,R,\gamma)
$$

where:

- $S$ is the set of possible states.
- $A$ is the set of possible actions.
- $P(s' \mid s,a)$ is the probability of reaching state $s'$ after taking action $a$ in state $s$.
- $R(s,a,s')$ is the reward associated with the transition from state $s$ to state $s'$ after taking action $a$.
- $\gamma$ is the discount factor, where $0\leq\gamma\leq1$.

### 12.6.1 Markov Property


The Markov property states that the future state depends on the current
state and action, rather than on the complete history of previous states
and actions:

$$
P(S_{t+1} \mid S_t,A_t,S_{t-1},A_{t-1},\ldots)
=
P(S_{t+1} \mid S_t,A_t)
$$

This property allows the problem to be represented using the current
state without requiring the entire interaction history, provided the
state has been defined appropriately.

## 12.7 Types of Reinforcement Learning Methods


### 12.7.1 Model-Based Reinforcement Learning


In model-based reinforcement learning, the agent uses or learns a model
of the environment. The model describes how the environment is expected
to change after an action and what reward may be received. The agent can
use this model to evaluate possible future actions.

### 12.7.2 Model-Free Reinforcement Learning


In model-free reinforcement learning, the agent learns from direct
interaction with the environment without explicitly learning a complete
model of its transition dynamics. Q-learning is an example.

### 12.7.3 Value-Based Methods


Value-based methods estimate the value of states or state-action pairs.
The agent uses these estimates to select actions. Q-learning is a widely
used value-based method.

### 12.7.4 Policy-Based Methods


Policy-based methods directly learn a policy that maps states to actions
or action probabilities. They can be useful when actions are continuous
or a direct policy representation is suitable.

### 12.7.5 Actor-Critic Methods


Actor-critic methods combine policy-based and value-based learning: -
The actor learns the policy and selects actions. - The critic evaluates
actions or states and provides feedback to improve the actor.

## 12.8 Q-Learning

Q-learning is a model-free, value-based reinforcement learning algorithm. It learns the quality of taking a particular action in a particular state. The action-value function is represented by $Q(s,a)$.

The Q-learning update rule is:

$$
Q(s,a) \leftarrow Q(s,a) + \alpha
\left[
r + \gamma \max_{a'} Q(s',a') - Q(s,a)
\right]
$$

where:

- $Q(s,a)$ is the current estimate of the action value.
- $\alpha$ is the learning rate, where $0<\alpha\leq1$.
- $r$ is the reward received.
- $\gamma$ is the discount factor.
- $s'$ is the next state.
- $a'$ represents a possible action in the next state.
- $\max_{a'}Q(s',a')$ is the maximum estimated action value among all possible actions in the next state.

The expression inside the square brackets is the temporal-difference
error. It measures the difference between the updated target estimate
and the current estimate.

### 12.8.1 Steps in the Q-Learning Algorithm


1. Initialise the Q-table with zeros or small values.
2. Observe the current state.
3. Select an action using an exploration-exploitation strategy.
4. Perform the action.
5. Observe the reward and next state.
6. Update the Q-value using the Q-learning update rule.
7. Move to the next state.
8. Repeat over multiple episodes.

An episode is one complete run of interaction, usually from an initial
state to a terminal state.

## 12.9 A Simple Grid Navigation Example


Consider an agent that must move through a small grid to reach a
target: - The agent starts at a specified cell. - The target cell
provides a positive reward. - An obstacle may be blocked or assigned a
penalty. - Each ordinary movement may have a small negative reward to
encourage shorter paths. - The episode ends when the agent reaches the
target or exceeds a maximum number of steps.

The agent initially does not know the best route. It tries different
actions, observes rewards, and updates its action-value estimates. After
many episodes, it may learn a policy that selects a suitable route to
the target.

## 12.10 Python Implementation: Q-Learning in a Simple Grid World


The following example implements a small grid-world problem using NumPy.
The agent starts at the top-left cell and must reach the bottom-right
cell.

Actions are numbered as follows: - 0: Up - 1: Down - 2: Left - 3: Right

The agent receives a negative reward for each movement and a positive
reward for reaching the goal.
```python
    import numpy as np

    # Grid dimensions
    rows, cols = 4, 4

    # States are numbered from 0 to 15
    n_states = rows * cols
    n_actions = 4

    # Actions: up, down, left, right
    actions = {
        0: (-1, 0),
        1: (1, 0),
        2: (0, -1),
        3: (0, 1)
    }

    start_state = 0
    goal_state = 15

    # Q-table
    Q = np.zeros((n_states, n_actions))

    # Learning parameters
    alpha = 0.1
    gamma = 0.9
    epsilon = 0.2
    episodes = 1000
    max_steps = 100

    def next_state(state, action):
        row = state // cols
        col = state % cols

        dr, dc = actions[action]

        new_row = row + dr
        new_col = col + dc

        # Prevent movement outside the grid
        new_row = max(0, min(rows - 1, new_row))
        new_col = max(0, min(cols - 1, new_col))

        return new_row * cols + new_col

    # Q-learning training
    for episode in range(episodes):
        state = start_state

        for step in range(max_steps):

            # Epsilon-greedy action selection
            if np.random.random() < epsilon:
                action = np.random.randint(n_actions)
            else:
                action = np.argmax(Q[state])

            # Execute action
            new_state = next_state(state, action)

            # Reward
            if new_state == goal_state:
                reward = 10
                done = True
            else:
                reward = -1
                done = False

            # Q-learning update
            best_next_value = np.max(Q[new_state])

            Q[state, action] += alpha * (
                reward + gamma * best_next_value - Q[state, action]
            )

            state = new_state

            if done:
                break

    print("Learned Q-table:")
    print(np.round(Q, 2))
```

### 12.10.1 Understanding the Code


-   The grid contains 16 states, one for each cell.
-   The Q-table stores four action values for every state.
-   The next_state() function calculates the next cell and prevents
    movement outside the grid.
-   The epsilon-greedy strategy allows the agent to explore and exploit.
-   The reward is 10 when the agent reaches the goal and -1 for other
    movements.
-   The Q-learning update gradually improves the action-value estimates.

The example does not include obstacles. Its boundary handling allows the
agent to remain in the same cell when it attempts to move outside the
grid.

## 12.11 Applications of Reinforcement Learning


### 12.11.1 Robotics


Robots can learn movement strategies, object manipulation, and
navigation through repeated interaction with their environment.

### 12.11.2 Game Playing


An agent can learn strategies for board games, video games, and
simulation environments by receiving rewards based on game outcomes.

### 12.11.3 Traffic Management


Traffic signal controllers can use reinforcement learning to adapt
signal timings to traffic conditions and reduce congestion.

### 12.11.4 Industrial Automation


Industrial systems can use reinforcement learning to optimise machine
operations, process parameters, and resource allocation.

### 12.11.5 Energy Management


Energy systems can learn control strategies for balancing energy demand,
storage, and supply.

### 12.11.6 Recommendation and Personalisation


Reinforcement learning can be applied to sequential recommendation
problems in which a system learns from user responses over time.

## 12.12 Advantages of Reinforcement Learning


-   It can learn through interaction without requiring labelled examples
    for every decision.
-   It is suitable for sequential decision-making problems.
-   It can optimise long-term outcomes rather than only immediate
    predictions.
-   It can adapt decisions based on feedback from the environment.
-   It can be applied to complex control and planning tasks.

## 12.13 Limitations and Challenges


-   Training may require a large number of interactions.
-   Poorly designed reward functions can lead to undesirable behaviour.
-   Exploration may be costly or unsafe in real-world environments.
-   Learning can be unstable or sensitive to algorithm parameters.
-   The learned policy may not generalise well to unfamiliar situations.
-   Complex models may be difficult to interpret.
-   Real-world deployment requires attention to safety, reliability, and
    monitoring.

## 12.14 Reinforcement Learning Compared with Supervised and Unsupervised Learning

| Feature | Supervised Learning | Unsupervised Learning | Reinforcement Learning |
|---|---|---|---|
| Learning input | Labelled data | Unlabelled data | Interaction with an environment |
| Feedback | Correct target labels | No explicit target labels | Rewards or penalties |
| Main objective | Learn a mapping from inputs to outputs | Discover patterns or structure | Maximise expected cumulative reward |
| Typical tasks | Classification and regression | Clustering and dimensionality reduction | Sequential decision-making and control |
| Example | Predicting whether a loan will default | Grouping customers by behaviour | Learning how to control a robot |

## 12.15 Summary


Reinforcement Learning is a machine learning approach in which an agent
learns to make decisions by interacting with an environment. The agent
observes states, selects actions, and receives rewards or penalties.

The main elements are the agent, environment, state, action, reward,
policy, value function, and return. The objective is to find a policy
that maximises expected cumulative reward.

Exploration allows the agent to discover the outcomes of different
actions, while exploitation uses existing knowledge to select actions
expected to provide high rewards. Balancing these activities is
important.

Many reinforcement learning problems can be represented as Markov
Decision Processes. Q-learning is a model-free algorithm that learns
action values using rewards and estimates of future value.

Reinforcement learning is applied in robotics, games, traffic
management, industrial automation, energy management, and recommendation
systems. However, it can require substantial training, careful reward
design, and attention to safety.

## 12.16 Review Questions


### Short-Answer Questions


1. Define reinforcement learning.
2. What is an agent in reinforcement learning?
3. Explain the role of the environment.
4. Define state and action with suitable examples.
5. What is a reward?
6. Define a policy.
7. What is meant by reward maximisation?
8. Explain the difference between exploration and exploitation.
9. What is a Markov Decision Process?
10. Define the discount factor.

### Descriptive Questions


1. Explain the basic elements of reinforcement learning with a suitable
    example.
2. Describe the interaction between an agent and an environment.
3. Explain the exploration-exploitation trade-off.
4. Describe the Markov property and its importance in reinforcement
    learning.
5. Explain the Q-learning algorithm and its update rule.
6. Compare model-based and model-free reinforcement learning.
7. Discuss the applications, advantages, and limitations of
    reinforcement learning.

### Practical Questions


1. Write a Python program to represent a simple grid environment using
    NumPy.
2. Modify the grid-world example to include one obstacle.
3. Change the reward for reaching the goal and observe how the learning
    process is affected.
4. Change the discount factor and discuss its effect on the learned
    action values.
5. Change the exploration probability and explain how it affects
    exploration and exploitation.
