## Getting started

https://docs.baskerville.ac.uk/

## Our project

Our Baskerville "project" is https://admin.baskerville.ac.uk/project/vjgo8416-llmscaffold

You need an account: ask David LJ.

Connect via `ssh` to `ssh username@login.baskerville.ac.uk` (some sort of 2FA will be required).

Job despatch is through SLURM.
- For example, `srun --account vjgo8416-llmscaffold --qos turing -- gpus=1 --time=30 --pty bash`

`nvidia-smi` to check available gpus (maybe)

Maybe to "load" various "modules"
- eg, `module load Python/3.11.3-GCCore-12.3.0`

Internet access is enabled: Can `git clone`, download model from HuggingFace, etc.

## Questions

- Where are the various folders?
- Is there common disk space for the project?
- Why the `--pty bash` option?




