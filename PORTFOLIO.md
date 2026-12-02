# Selected projects

## Robotics simulation and offline reinforcement learning

**Swinburne University of Technology · 2026 team capstone**

We investigated whether an offline reinforcement learning policy could forget selected training trajectories while preserving useful behaviour on robotics simulation benchmarks. Our team won the **Best Project Award (Cyber Security)** at Swinburne’s 2026 Capstone Project Expo.

### My contributions

- Served as lead developer during Project A’s third sprint, co-ordinated technical work and documented experiment progress and blockers. I also wrote the proposal’s risk-management section.
- Got the FrankaKitchen graphical simulation running locally using MuJoCo and Gymnasium-Robotics. On OzSTAR, I resolved a shared-library issue and ran the trained-policy evaluator over 50 episodes.
- Configured Python dependencies and Apptainer environments, worked with Slurm jobs and checkpoints, and supported IQL and CQL baseline evaluation.
- Ran a headless SAPIEN physics test on an OzSTAR A100. The full ManiSkill2 PickCube environment still hit a Vulkan compatibility issue, so the longer TD3+BC training runs were conducted locally.
- Investigated TD3+BC stability by comparing action scaling, critic loss, Q-value estimates and rollout behaviour. Critic loss and Q-values continued diverging after one million training steps on PickCube.
- Contributed to the team’s review of trajectory unlearning and backdoor robustness results, including limitations for the final handover.

This project shaped how I validate experiments. I check simulation behaviour and evaluation metrics alongside training logs, even when a run completes and writes a final checkpoint.

## Carto

**Mobile budgeting app · In development**

I’m developing Carto to help Australian shoppers track spending during a shop and across a budget period. The app keeps a running cart total, can look up supported barcodes and lets users review and correct receipt details before saving a purchase.

The app uses Expo, React Native and TypeScript, with an Express backend and per-account data access. The codebase includes checks for cart, barcode and dashboard behaviour. Receipt recognition is optional during development, and the project has private test access.

## Malware analysis and detection

**Swinburne cybersecurity coursework**

I performed static analysis on an XtremeRAT sample using Detect It Easy and extracted strings. I used the indicators to build a YARA rule and checked it against target and benign files. Benign matches prompted me to refine the rule.

## Legal study dashboard

**Web app prototype**

I prototyped a React dashboard for organising legal study material. The interface brings together a case-summary builder, notebook and task list. It uses Vite and Tailwind CSS.

## Related coursework

- **Software testing** · Designed input cases for arithmetic logic faults and used metamorphic testing to check relationships between outputs.
- **Cybersecurity ethics and policy** · Analysed privacy and governance trade-offs in facial recognition, including necessity and proportionality, retention and independent evidence for vendor claims.
