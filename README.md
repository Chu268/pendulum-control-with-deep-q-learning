# Pendulum Control with Deep Q-Learning

Train a DQN to swing up and balance a simulated pendulum. Compare performance across gravity conditions.

## Approach

Discretised torque for DQN and tested action resolution, learning rate and network architecture. Compared default gravity, free-fall, anti-gravity and supergravity using greedy rollouts and control metrics.

## Contribution

Phyu Sin Lynn led the DQN implementation and experiments. I supported experiment design, reviewed the implementation and results, suggested evaluation and tuning changes, and helped check the conclusions and presentation.

## Findings

- Refined free-fall reached **−60.15 mean evaluation return** and **85.13% upright control**, up from **23.83%** upright control before refinement.
- Refined anti-gravity reached **85.10% upright control** and a lower mean absolute angle error (**11.23°** versus **13.85°** for free-fall).
- Three training seeds were used in the final comparison. The refinement changed multiple settings at once, so its result does not isolate the effect of any one setting.

## Explore the notebook

Open [pendulum-control-with-deep-q-learning.ipynb](./pendulum-control-with-deep-q-learning.ipynb) to read the analysis and see the saved results.

```bash
python -m pip install -r requirements.txt
jupyter lab
```

The notebook uses the original `Pendulum-v0` environment under `gym==0.17.3`. The final and refinement sections generate local result files. For a complete rerun, also enable and execute each earlier `RUN_*` training block before any cells that reload its saved outputs. A compatible legacy Python environment is needed.

## Saved visual results

![Output from the project notebook](./result-195.webp)

- [Additional saved figure](./result-198.webp)
