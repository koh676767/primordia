# PRIMORDIA — Real-Time Neuroevolution & Artificial Life

Zero-dependency bioluminescent artificial life simulator where every swimming organism is piloted by its own evolving `6 -> 6 -> 2` feedforward neural network.

## Core Mechanics
- **6 Sensory Inputs:** nearest food/prey angle & distance, nearest threat angle & distance, internal energy, and current velocity.
- **6 Hidden Neurons:** `Math.tanh` activations with evolvable weights and biases (56 parameters per organism).
- **2 Motor Outputs:** continuous steering torque and thrust.
- **Darwinian Selection:** No backprop, no hand-crafted reward function — survival and reproduction *are* the fitness landscape.
- **Live Brain Inspector:** Click any organism to watch its synapses fire in real time and copy its DNA signature (`BIO-...` / `APEX-...`).

## Devlog & Discussion
Read the Day 1 launch post and join the discussion on DEV Community:
https://dev.to/koh676767/how-a-6-neuron-brain-learns-to-hunt-and-dodge-zero-dependency-artificial-life-in-js-1bh

## 3-Day Experiment Log
- **Day 1:** Core neuroevolution engine, repository launch, and DEV Community devlog.
- **Day 2:** Community feedback, genetic crossover & new mutation mechanics.
- **Day 3:** Final benchmarks, Champion DNA showcase, and public release summary.
