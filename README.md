# Innocent Emmanuel

I'm building [troodon](https://github.com/InnoEmma/troodon), a compact vision-language-action model for robot manipulation.

A frozen vision-language backbone (SigLIP-base and SmolLM2-360M) feeds a 141.6M flow-matching action expert. The model predicts action chunks of 50 steps and is evaluated by task success rate in simulation.

The expert's transformer block is implemented and tested. Next: an action-chunking baseline on MuJoCo Lift.

**Interests:** robot learning, imitation learning, vision-language-action models.