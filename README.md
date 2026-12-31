# Neural Nets & Genetics — Unity learning experiment

A 2020 Unity/C# experiment exploring neural-network-driven virtual car agents and population-based evolution. It is not a production machine-learning framework or a trained model release.

## What to inspect
- `Assets/DeepLerning/Scripts/NeuralNet (With Genetic Algorithm)/NeuralNetwork.cs`: matrix-based inputs, hidden layers, weights and biases using MathNet.Numerics.
- `Assets/DeepLerning/Scripts/Algorithms/GeneticsManager.cs`: population initialization, selection, crossover and mutation parameters.
- `Assets/DeepLerning/Scripts/Gameplay/Agents/AgentController.cs`: simulation controller and fitness-related state.
- `Assets/DeepLerning/Scenes/`: saved example scenes.

## Why this matters
It demonstrates the link between mathematical representation, experimental search algorithms and a visual simulation. The implementation is presented as an educational prototype; no claim of learning convergence, benchmark performance or originality of third-party libraries is made.

## Setup
Use Unity **2020.1.2f1**, confirm the MathNet.Numerics dependency and inspect a saved scene in a clean copy. Compilation, learning behavior and current runtime compatibility have not been verified.
