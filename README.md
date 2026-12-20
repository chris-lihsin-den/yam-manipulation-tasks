# Simulated manipulation tasks for bimanual YAM arms

Tasks I designed and built for bimanual I2RT YAM arms in NVIDIA Isaac Lab (Isaac Lab-Arena), each with a full-size scene, a scorer that checks the whole result, and a scripted demo. Li-Hsin (Chris) Den, M.S. Mechanical Engineering, USC.

| Task | What the robot does | Demo |
|---|---|---|
| [Clipper-over-comb taper](clipper-comb-taper/) | Cuts a taper on a training head with clippers over a comb; about 25,000 simulated hair strands, scored on an 896-point grid | 895 of 896 points right |
| [Manual cup sealer](cup-sealer-seal/) | Seats a cup of milk tea in a lever sealer, pulls the spring-loaded lever down for a 3 s seal, and lets it back up | Score 1.0 |

Each folder has the task file, the scoring rules, and notes on how I diagnosed and fixed the demo in simulation.
