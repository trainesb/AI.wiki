Goal-oriented algorithms, that learns how to obtain a goal or optimize along a particular dimension (Get the most points throughout the whole game)

## Reinforcement Learning

- **Agent:** takes actions
   - A drone making a delivery
   - Super Mario navigating a video game
   - The algorithm is the **agent**
   - In real life the **agent** is you
- **Action (A):** ```A``` is the set of all possible moves the agent can make. The **agent** usually choose from a list of possible actions.
   - For video game: [right, left, up, down]
   - For the stock market: [buy, sell, hold]
   - For a drone: [many different velocities and accelerations in a 3D space
 - **Discount Factor:** is multiplied by future rewards discovered by the agent to lower these rewards' effect on the agent's choice of action (future rewards are worth less then intimidate ones).
 - **Environment:** an environment where when the agent moves, the environment responds to the agent. The environment takes the agent's current state and action as input, and returns the agent's reward and its next state.
 - **State (S):** a concrete and immediate situation that the agent finds itself in (a specific place and moment)
 - **Reward (R):** the feedback that is used to measure the success or failure of an agent's action in a given state.
   - In a video game, when Mario gets a coin his points go up.
 - **Policy (π):** The strategy the agent uses to decide its next action given the current state.
 - **Value (V):** Expected long-term return with discount, as opposed to the short-term reward ```R```
   - **```Vπ(s)```:** The expected long-term return of the current state under policy ```π```.
   - "In the long run, we are all dead." -> therefore future rewards must appreciate
 - **Q-value or action-value (Q):** similar to value, but accepts the current action ```a``` as an extra parameter
   - **```Qπ(s, a)```:** the long-term return of an action tacking action ```a``` under policy ```π``` from the current state ```s```.
   - Maps state-action pairs to rewards
 - **Trajectory:** A sequence of states and actions that influence those states.

![simple Reinforcement Learning schema](https://skymind.ai/images/wiki/simple_RL_schema.png)

Reinforcement Learning can only be sequential in terms of state-action pairs that occur one after another.