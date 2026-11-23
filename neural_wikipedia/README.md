# Neural Wikipedia Configuration

Three separate models:
1. Index
2. Encyclopedia (Logic Wikipedia)
3. Language Model

Each model has:
- Channels: up_down, width, depth
- Temporal state: current, previous, next

Spheres = nested deployments.
Central processor = synchronizer.
