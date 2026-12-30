# Autonomous Driving Simulation using Deep Q-Learning

A reinforcement learning academic project by Sudhanshu Yadav. A simulated car navigates a two-dimensional, user-drawn obstacle environment and learns goal-directed steering using a Deep Q-Network (DQN).

## Project overview
- Three virtual sensors observe nearby obstacles.
- The state includes sensor readings and goal orientation.
- A small PyTorch neural network approximates Q-values for three steering actions.
- Experience replay, shaped rewards, and smooth L1 loss support learning.
- Kivy displays the environment and provides controls to draw obstacles, clear the map, save checkpoints, and load locally saved model state.
- Matplotlib plots a running reward score when saving.

## Architecture

```mermaid
flowchart LR
  A[2D simulation] --> B[Sensor readings and orientation]
  B --> C[DQN]
  C --> D[Steering action]
  D --> A
  A --> E[Reward and experience]
  E --> F[Replay memory]
  F --> C
```

## Run locally

Use a Python environment with PyTorch, Kivy, NumPy, and Matplotlib:

```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS/Linux:
# source .venv/bin/activate
python -m pip install -r requirements.txt
python map.py
```

Draw obstacles inside the simulation and observe the agent's behavior. The **Clear** button resets the obstacle map. **Save** saves the current model locally and plots the reward score; **Load** reloads locally generated model state. No pre-trained binary checkpoint is included.

## Files
- `ai.py`: neural network, replay memory, DQN learning, checkpoints.
- `map.py`: virtual car, simulated environment, reward logic and interface controls.
- `car.kv`: Kivy layout and visualization.
- `requirements.txt`: Python dependencies.

## Limitations

This is an educational 2D simulation, not a real-vehicle control system. It is not designed, trained, or validated for road use. Learning behavior depends on the reward design and training interactions. No measured success rate or real-world safety claim is made. The source is adapted for current dependency syntax, but the interactive simulation has not been re-tested in this environment.
