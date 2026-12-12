# CrowdSPH

**A Learnable Weakly Compressible SPH Model for Dense Crowd Simulation**

Tengfeng Lin, Chuanbo Hua, Lurong Xu, Seunghee Park, Majid Sarvi, and Inhi Kim  
**AAAI-27** · [Read the paper on arXiv](https://arxiv.org/abs/2612.14653)

## How a crowd moves through a bottleneck

When people converge on a narrow exit, those at the front have little room to move independently. CrowdSPH models how the surrounding crowd constrains each person’s motion. It uses weakly compressible smoothed particle hydrodynamics (SPH) to turn differences in local pressure into forces on individual pedestrians.

From recorded trajectories, CrowdSPH learns to estimate the density around each pedestrian and how that density translates into pressure. At every step, the simulator combines the resulting pressure force with the pull toward the exit and the force from nearby walls.

[![CrowdSPH diagram showing how local motion determines density and pressure, and how the resulting force moves each pedestrian.](https://arxiv.org/html/2612.14653v1/P3_Framework.png)](https://arxiv.org/html/2612.14653v1#S4.F2)

*Figure 2 from the paper. The lower panel traces how the model estimates density and pressure. The upper panel shows where the pressure force enters the motion update.*

## What the experiments show

The Jülich evacuation experiments test both where individuals walk and how many people pass through the bottleneck over time. With no retraining, CrowdSPH had the lowest average position error and net-flow error among the methods compared when results were pooled across four previously unseen corridor widths (1.2, 2.3, 3.4, and 4.5 m).

## Project timeline

- **2026-12-12** · Public project page launched.
- **2026-12-09** · First version of the paper submitted to arXiv.

---

code will release soon
