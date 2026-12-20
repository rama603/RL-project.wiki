

## Summary

Completed the DQN training and hyperparameter optimization component for the Adaptive Network Defense RL project.

## Work Completed

- Implemented the DQN training pipeline using Stable-Baselines3.
- Configured reward scaling, experiment logging, and model saving.
- Conducted hyperparameter experiments:
  - Discount factor (γ): 0.90, 0.95, 0.99.
  - Learning rate: 0.0001, 0.0005, 0.001.
  - Exploration fraction: 0.1, 0.3, 0.5.
- Selected configurations based on preliminary training results.
- Completed 1,000,000-step training runs on Medium and Hard using three random seeds (42, 123, 456).
- Analyzed training performance and generated learning curves and summary statistics.

## Main Findings

- **Medium:** Consistent improvement across all three seeds, with relatively stable learning after approximately 400K–500K steps.
- **Hard:** Improvement during training, but substantial fluctuations and no clear convergence.
- Longer training does not guarantee better final policy performance.

## Final Configurations

**Medium**
- Algorithm: DQN
- Learning rate: 0.0001
- Gamma: 0.99
- Exploration fraction: 0.3
- Timesteps: 1,000,000
- Seeds: 42, 123, 456

**Hard**
- Algorithm: DQN
- Learning rate: 0.001
- Gamma: 0.99
- Exploration fraction: 0.3
- Timesteps: 1,000,000
- Seeds: 42, 123, 456

## Next Steps for the Team

- **Member 1:** Maintain and verify the cybersecurity environment.
- **Member 2:** DQN work completed; provide model and training documentation for integration.
- **Member 3:** Implement evaluation and baseline comparisons, including robustness testing.
- **Member 4:** Develop PPO training and support final integration and visualization, subject to team agreement.

## Important Notes

- Training performance is not a substitute for independent policy evaluation.
- DQN versus PPO comparisons must use consistent evaluation conditions.
- Mixed-difficulty training remains a separate experimental investigation and is not part of this PR.