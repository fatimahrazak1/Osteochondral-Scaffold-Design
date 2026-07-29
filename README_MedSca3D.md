# MedSca3D: MRI-Guided Physics-Constrained Deep Generative Modelling for Personalized Osteochondral Scaffold Design

## Overview

MedSca3D is a research framework for generating patient-specific
osteochondral scaffolds directly from knee magnetic resonance imaging
(MRI). The framework integrates medical image segmentation,
anatomy-conditioned latent diffusion, vector-quantized variational
autoencoders (VQ-VAE), gradient porosity modelling, and a
physics-informed finite element surrogate to produce printable scaffold
geometries suitable for additive manufacturing. The objective is to
bridge the gap between clinical imaging and computational scaffold
generation by producing anatomically conforming, biomechanically
compatible, and manufacturing-aware scaffold designs.

Unlike conventional scaffold design approaches that rely on manually
designed CAD models or predefined TPMS templates, MedSca3D uses
MRI-derived anatomical information to condition the generative process.
Three conditioning tensors are extracted from patient imaging: the
defect void mask, the subchondral support field, and the cartilage depth
field. These tensors guide a conditional latent diffusion model to
synthesize scaffold geometry and voxel-level porosity simultaneously.

## Repository Contents

    MedSca3D/
    ├── src/
    ├── notebooks/
    ├── docs/
    ├── data/
    ├── models/
    ├── results/
    ├── README.md
    ├── requirements.txt
    ├── LICENSE
    ├── CITATION.cff
    └── .gitignore

The **src** directory contains the implementation of preprocessing,
model training, inference, utility functions, and evaluation scripts.
The **notebooks** folder provides visualization utilities for
qualitative analysis. The **docs** folder contains the accompanying
manuscript and supplementary documentation. The **data** directory is
intentionally empty because the public datasets must be downloaded
separately according to their respective licenses. The **models**
directory stores trained checkpoints, while **results** contains
generated scaffold geometries, evaluation metrics, figures, and STL
outputs.

## Methodology

The computational workflow consists of four sequential stages.

1.  MRI preprocessing and anatomical conditioning.
2.  VQ-VAE latent representation learning.
3.  Anatomy-conditioned latent diffusion for scaffold synthesis.
4.  Physics-informed biomechanical optimization and STL generation.

MRI volumes undergo bias correction, intensity normalization,
resampling, and cropping before segmentation. A three-dimensional U-Net
predicts bone, cartilage, and subchondral structures. Synthetic
osteochondral defects are generated programmatically to create scaffold
design targets.

The VQ-VAE compresses dual-channel scaffold volumes into a discrete
latent representation. A conditional diffusion model learns the
probability distribution of scaffold geometries within this latent space
while using MRI-derived conditioning fields through cross-attention
layers.

To improve biomechanical compatibility, a frozen neural finite element
surrogate predicts von Mises stress during training. The surrogate acts
as a differentiable critic that encourages mechanically realistic
scaffold structures without requiring expensive finite element
simulations during inference.

Finally, marching cubes converts generated voxel representations into
watertight meshes. TPMS parameter mapping creates internal porous
architectures, and geometric filtering ensures printability before
exporting STL models.

## Features

-   MRI-guided personalized scaffold generation
-   Anatomy-conditioned latent diffusion
-   Dual-channel prediction of geometry and porosity
-   Gradient porosity modelling
-   Physics-informed optimization
-   STL generation
-   TPMS lattice integration
-   Modular PyTorch implementation
-   Reproducible research pipeline
-   Support for visualization and quantitative evaluation

## Datasets

The implementation is designed around publicly available datasets.

-   Osteoarthritis Initiative (OAI)
-   OAI-derived cartilage annotations
-   SKI10 knee segmentation dataset

Users should download these datasets independently while complying with
their licensing and ethical requirements.

## Installation

Clone the repository.

    git clone https://github.com/yourusername/MedSca3D.git
    cd MedSca3D

Create a virtual environment and install dependencies.

    pip install -r requirements.txt

Recommended software includes Python 3.11, PyTorch, MONAI, NumPy, SciPy,
SimpleITK, scikit-image, VTK, trimesh, pandas, and FEniCS for surrogate
training.

## Training Workflow

Train the segmentation model first. Next, generate anatomical
conditioning tensors and construct the TPMS scaffold corpus. Train the
VQ-VAE to learn the latent representation. Freeze the encoder and
decoder, then train the diffusion model using anatomy-conditioned latent
codes. After surrogate pretraining, integrate the stress compatibility
loss and optimize the complete diffusion framework. Finally, perform
deterministic DDIM inference to generate scaffold geometry.

## Inference

Provide a preprocessed MRI volume and conditioning tensors. The
framework generates scaffold occupancy and porosity fields before
exporting an STL model suitable for downstream additive manufacturing
workflows.

## Evaluation

Representative evaluation metrics include Dice Similarity Coefficient,
Defect Volume Overlap, Porosity RMSE, Gradient Profile Correlation,
Young's Modulus Relative Error, Stress Concentration Factor, inference
time, and qualitative visualization.

## Reproducibility

Random seeds should be fixed for Python, NumPy, and PyTorch. Training
configuration files should record hyperparameters, optimizer settings,
dataset partitions, and checkpoint locations. Experiments should be
executed on GPUs supporting mixed precision training for efficient
memory utilization.

## Citation

If this repository contributes to your research, please cite the
accompanying publication describing MedSca3D.

## License

This repository is released under the MIT License. Dataset licenses
remain the property of their respective providers.

## Acknowledgements

The framework builds upon publicly available biomedical imaging
resources, open-source deep learning libraries, and the scientific
community working in medical image analysis, tissue engineering, and
computational biomechanics. The authors acknowledge the maintainers of
the Osteoarthritis Initiative, SKI10, PyTorch, MONAI, SimpleITK, and
FEniCS projects for enabling reproducible scientific research.
