# Clipper-over-comb taper on a training head

Two YAM arms cut a taper on the back of a training head with clippers over a comb, simulated in NVIDIA Isaac Lab. Barbers and hairstylists (about 670,000 workers in the U.S., O*NET 39-5011 and 39-5012) do this as a core part of their job.

## Demo

https://github.com/user-attachments/assets/368d06a4-f74e-4b84-a6c1-67b9c38f7814

*2× speed. Left to right: left wrist camera, right wrist camera, overhead camera.*

The scripted demo leaves **895 of 896** grid points within tolerance (task score 0.899), on two consecutive runs.

## What I built

- **Hair**: about 25,000 simulated hair strands (USD BasisCurves), about 10,000 of them in the trim area, combed down at 80°. Cutting shortens each strand to the length set at its nearest scoring point.
- **Tools**: a comb with a 7 mm spine and 40 teeth, and a clipper blade with 22 teeth.
- **Scorer**: checks the whole trim area, not sample points.
- **Scripted demo** for both arms.

## Scoring

- A 28 × 32 grid of **896 points** covers the trim area.
- Target taper: **8 mm at the bottom to 22 mm at the top**. A point passes within 2 mm shorter or 3 mm longer than its target.
- The scorer also checks for **step lines** (neighbouring points more than 2 mm apart) and whether the edge **blends** into the uncut hair.
- Score is **0** if any point is cut below 5 mm, the clipper touches the ear, or the comb is not used.

## Diagnosing and fixing the demo

When the arm reached down to the nape, the comb landed **4–5 mm farther** from the head than planned. I traced the error to the arm's reach pose and added compensation to the demo: a lower trim offset of 7.5 mm, per-section corrections, and a 0.5 mm face offset. With these, the demo held 895 of 896 points on repeated runs.

## Files

| File | What |
|---|---|
| `clipper_comb.py` | Task file: scene, hair, tools, `score()`, and the scripted `demo()` |
| `hingekit.py` | Helper for building jointed fixtures |
| `task.json` | Task details: instruction, setup, scoring rubric |

Running the task needs the `yam_arena` embodiment for Isaac Lab-Arena, which is not included here. I ran it on an NVIDIA L40S GPU on USC's CARC cluster.
