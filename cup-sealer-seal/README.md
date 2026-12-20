# Seal a drink on a manual cup sealer

Two YAM arms seal a cup of milk tea on a full-size manual cup sealer, the lever-press machine used in bubble tea and drink shops, simulated in NVIDIA Isaac Lab. One arm seats the cup in the holder and withdraws; the other pulls the spring-loaded lever down, holds it for the seal, and lets it return.

Instruction given to the robot: **"Seal the drink."**

## Demo

https://github.com/user-attachments/assets/b84ef314-fd9d-4336-9176-52205cb64712

*Overhead camera. The left arm seats the cup in the holder; the right arm pulls the lever down, holds it for the seal, and lets it back up.*

The scripted demo scores **1.0** in about 31 seconds of robot time.

## What I built

- **The sealer, at full size**: an 11 kg steel machine with a 32 × 23 × 5 cm base, a 74 mm square cup holder 20 mm deep, and a 110 mm PTFE heat plate. The lever pivots 52 cm forward and 24 cm above the table, has a red handle 26 mm across and 14 cm long, and is held up at 35° by a spring. I modelled the lever as a hinged part with a spring-return joint.
- **The cup**: a 16 oz PP cup (95 mm rim, 64 mm base, 144 mm tall) filled with milk tea to 2 cm below the rim, 0.35 kg in all.
- **The scorer** and a **scripted demo** for both arms.

## Scoring

- **Seated**: the cup's base within 3 mm of the holder floor, its centre within 7.5 mm, tilted under 4°.
- **Sealed**: 36 points around the rim, each within 1 mm of the heat plate, held for 3 seconds.
- Score steps: **0.3** seated · **0.45** pressed but under 3 s · **0.55** partly sealed (27–35 points) · **0.7** fully sealed · **1.0** fully sealed and the lever back above 25°.
- Score is **0** if the drink spills (cup tilted past 23°) or a gripper is in the pinch zone while the lever is below 15°.

## Diagnosing and fixing the demo

- **The handle lagged its target.** The arm's joints are position servos that give under load, and against the lever spring (about 10 N at the handle) the handle trailed its target by about 8°. The plate meets the rim at 0°, so the demo pulls toward −16° along the lever's arc, slowing near the rim, and holds there for 4 seconds so the plate presses the whole rim.
- **The cup swung in the grip.** A level grip touches the cup along a short line, so the full cup turned about the jaws. Gripping it 50° downward, just under the rim and above the drink's centre of mass, gives each pad a long contact line and keeps the cup upright.
- **The rim is wider than the open jaws.** After letting go, the hand pulls straight back out of the machine, under the rim, before moving away.

## Files

| File | What |
|---|---|
| `cup_sealer_seal.py` | Task file: scene, `score()`, and the scripted `demo()` |
| `hingekit.py` | Helper I wrote for multi-shape parts and spring-return hinges in Isaac Lab |
| `task.json` | Task details: instruction, setup, scoring rubric |

Running the task needs the `yam_arena` embodiment for Isaac Lab-Arena, which is not included here.
