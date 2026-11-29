# ActPrune: Action-Sensitive Pruning of Gaussian World Models for Robotic Manipulation

**Jingxing Li** et al., Arizona State University

**Paper:** coming soon on arXiv  
**Code:** coming soon

## Overview

3D Gaussian world models let manipulation policies act on the predicted motion of objects, but fitting and reading tens of thousands of Gaussians at every step is costly. Existing Gaussian pruning criteria were designed for view synthesis and rank each Gaussian by its contribution to the rendered image. A robot, however, is judged by whether its task succeeds.

ActPrune is a training-free criterion that scores each Gaussian by how sensitive the policy's predicted action is to its position and motion. It keeps all robot Gaussians and fills the remaining budget with the highest-scoring others, while the policy stays frozen and the world model keeps fitting online.

## Highlights

- Prunes **97% of non-robot Gaussians** on PhysMani-Bench while staying on par with the full model (46.3% vs. 44.7% mean success over 16 task variants).
- Opacity and four rendering-based pruning criteria (LightGaussian, PUP 3D-GS, FastGS, Taming 3DGS) fall to 37.3–42.8% at the same budget.
- **Rendering quality does not decide policy success:** the best-rendering criteria keep almost none of the task objects, while ActPrune renders worst yet succeeds most.
- Cuts peak GPU memory from 3.6 to 2.2 GiB and makes each decision 1.13× faster.

## Citation

Coming soon.
