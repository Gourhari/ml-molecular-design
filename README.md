# Machine learning for molecular design: NeVAE

Code for **NeVAE**, a variational autoencoder for molecular graphs. Its encoder and decoder respect the special features of molecules: graphs that are not grid-like, invariance to the numbering of atoms, and different numbers of atoms and bonds. A trained model generates new, valid molecules and can be steered towards molecules with desired properties.

| Folder | Model | What it adds |
|---|---|---|
| [`nevae/`](nevae) | NeVAE | Learns from and generates molecular graphs (atoms and bond types) |
| [`nevae_3d/`](nevae_3d) | NeVAE with 3D coordinates | Also generates the spatial coordinates of the atoms; uses Gaussian 09 |
| [`nevae_rl/`](nevae_rl) | Property-optimized decoder | Fine-tunes a trained NeVAE with reinforcement learning towards molecules with better scores (e.g., synthetic accessibility and logP) |

Each folder has its own README with the training and sampling commands.

## Requirements

- Python with TensorFlow 1.4.1
- RDKit ≥ 2016.03.4
- NetworkX 2.0
- Gaussian 09, for `nevae_3d/` only

## Papers

- B. Samanta, A. De, G. Jana, P. K. Chattaraj, N. Ganguly, M. Gomez-Rodriguez, "NeVAE: A Deep Generative Model for Molecular Graphs", *Proc. AAAI Conf. Artif. Intell.* **2019**, *33*. [AAAI](https://aaai.org/ojs/index.php/AAAI/article/view/3903) · [arXiv:1802.05283](https://arxiv.org/abs/1802.05283)
- B. Samanta, A. De, G. Jana, V. Gómez, P. K. Chattaraj, N. Ganguly, M. Gomez-Rodriguez, "NEVAE: A Deep Generative Model for Molecular Graphs", *J. Mach. Learn. Res.* **2020**, *21* (114), 1–33. [JMLR](https://jmlr.org/papers/v21/19-671.html)

The official repository of the project is [MPI-SWS/nevae](https://github.com/MPI-SWS/nevae). `nevae_rl/sascorer.py` is the synthetic-accessibility score of P. Ertl and A. Schuffenhauer (*J. Cheminf.* **2009**, *1*, 8) as distributed with RDKit.
