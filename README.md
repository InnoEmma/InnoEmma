# Innocent Emmanuel

Mechatronics engineering student at the University of Port Harcourt (2022–2027). I build robot-learning systems from scratch in PyTorch.

I work on vision-language-action models for robot manipulation.

## troodon

[troodon](https://github.com/InnoEmma/troodon) is a compact vision-language-action model I am building from scratch.

- 600.0M parameters: a frozen vision-language backbone (SigLIP-base + SmolLM2-360M, 453M) and a 141.6M flow-matching action expert. 147.0M trainable.
- It predicts 50-step action chunks at 30 Hz and is evaluated by task success rate with confidence intervals in simulation.
- Current status: the action expert's transformer block is implemented and tested (141,582,336 parameters). Next is an action-chunking baseline on MuJoCo Lift.

## Interests

Robot learning, imitation learning, and vision-language-action models.

## Open to

Research internships, Master's and PhD positions, research collaboration, and engineering roles.

Email: thatis771@gmail.com · Nigeria