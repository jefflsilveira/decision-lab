# Decision Making Lab

Interactive demos for a talk on decision making: a robot in a maze, a race car in a corner and a game of tic-tac-toe, all solved with the Bellman equation.

**[Open the lab](https://jefflsilveira.github.io/decision-lab/)**

## What's inside

- **Grid world**: value iteration, sweeping until the values stop changing. Draw walls, change the move cost and watch the values spread from the goal.
- **Racing**: value iteration over ~1M states (position, heading, speed). Sweeping backward from the finish line, one pass is enough. The racing line and the braking point fall out of the math.
- **Tic-tac-toe**: two agents learn by self-play with TD learning.
- **Super tic-tac-toe**: too big for a table, so it uses Monte Carlo tree search.
- **Racing in real time**: sampling-based MPC, with an optional value map as terminal cost, raced against a PID.

## Running it

It's a single `index.html` with no build step and no dependencies. Open it in a browser, or use the link above.

## About

Made for the talk *"O que um jogo da velha, um robô e um carro de corrida têm em comum?"* (S3E, 2026).
