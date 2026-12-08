# Hello, I'm Passant

Simulation engineer in computational photonics: FEM, EME, GPU acceleration and inverse design.

## About me

I'm an M.Sc. Physics student at the American University in Cairo, working on integrated and silicon photonics.
I build numerical solvers for Maxwell's equations (FEM, FDM, eigenmode expansion), speed them up on GPUs with custom CUDA kernels,
and use adjoint-based inverse design and machine learning to design photonic components: slot waveguides, Bragg gratings,
coupled multi-slot sensors in Si and Si₃N₄, and on-chip spectrometers. I check every solver against analytical benchmarks
or independent finite-difference references. I have four peer-reviewed publications and contribute to open-source photonics software.

### Follow me

<a href="https://passanthesham-sudo.github.io"><img src="https://img.shields.io/badge/-passanthesham--sudo.github.io-555555?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=555555&color=29b093" alt="Website"></a>
<a href="mailto:passant.hesham@aucegypt.edu"><img src="https://img.shields.io/badge/-passant.hesham@aucegypt.edu-555555?style=for-the-badge&logo=gmail&logoColor=white&labelColor=555555&color=D14836" alt="Email"></a>
<a href="https://www.linkedin.com/in/passanthesham-24325021a"><img src="https://img.shields.io/badge/-LinkedIn-555555?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=555555&color=0A66C2" alt="LinkedIn"></a>
<a href="https://github.com/passanthesham-sudo"><img src="https://img.shields.io/badge/-GitHub-555555?style=for-the-badge&logo=github&logoColor=white&labelColor=555555&color=2088FF" alt="GitHub"></a>

## Research

<a href="https://doi.org/10.1117/12.3082952"><img src="https://img.shields.io/badge/SPIE-2026-1E5AA8?style=flat-square" alt="SPIE 2026"></a>
**AI-enhanced multislot optical gas sensors**

<a href="https://doi.org/10.1088/2040-8986/ae074d"><img src="https://img.shields.io/badge/J._Opt.-2025-B31B1B?style=flat-square" alt="J. Opt. 2025"></a>
**Silicon nitride based biosensor using an array of coupled multi-slot waveguide structures**

<a href="https://doi.org/10.3390/photonics12060608"><img src="https://img.shields.io/badge/Photonics-2025-29B093?style=flat-square" alt="Photonics 2025"></a>
**On-chip silicon waveguide Bragg grating based polymer slot for gas sensing**

<a href="https://doi.org/10.1117/12.3043612"><img src="https://img.shields.io/badge/SPIE-2025-1E5AA8?style=flat-square" alt="SPIE 2025"></a>
**Machine learning-based photonic integrated spectrometer**

## Code

Here are some of the projects I work on.

----------------------------------------------------------------------------------------------------------------------

### full-vectorial-fem

<a href="https://github.com/passanthesham-sudo/full-vectorial-fem"><img src="https://img.shields.io/badge/MATLAB-FEM-e16737?style=flat-square" alt="MATLAB"></a>

*Full-vectorial FEM solver for optical fiber guided modes, with Nédélec edge elements and cylindrical PML boundary conditions.*

[github.com/passanthesham-sudo/full-vectorial-fem](https://github.com/passanthesham-sudo/full-vectorial-fem)

----------------------------------------------------------------------------------------------------------------------

### femwell (open-source contribution)

<a href="https://github.com/HelgeGehring/femwell"><img src="https://img.shields.io/badge/Python-contributor-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"></a>

*Found and fixed a factor-of-2 error in the perturbation-theory effective-index sensitivity formula of this photonics FEM library,
confirmed by derivation and a finite-difference convergence study. Added a pytest regression test and a documentation example (PR #243).*

[github.com/HelgeGehring/femwell](https://github.com/HelgeGehring/femwell)

----------------------------------------------------------------------------------------------------------------------

### fdtdx (open-source contribution)

<a href="https://github.com/ymahlau/fdtdx"><img src="https://img.shields.io/badge/Python_·_JAX-contributor-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"></a>

*Fixed a bug in the source anisotropy check of this JAX-based, GPU-accelerated FDTD inverse-design framework: the check compared permittivity
instead of permeability components, so materials with μ_x = μ_y ≠ μ_z were silently accepted. Added a pytest regression test (PR #486, fixes #436).*

[github.com/ymahlau/fdtdx](https://github.com/ymahlau/fdtdx)

----------------------------------------------------------------------------------------------------------------------

### nlp-lab1

<a href="https://github.com/passanthesham-sudo/nlp-lab1"><img src="https://img.shields.io/badge/Python-FastAPI_·_Docker_·_MLflow-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"></a>

*End-to-end NLP system: sentiment classifier and BM25 search engine, with experiments tracked in MLflow, data versioned with DVC,
and deployment as a containerized FastAPI service.*

[github.com/passanthesham-sudo/nlp-lab1](https://github.com/passanthesham-sudo/nlp-lab1)

----------------------------------------------------------------------------------------------------------------------

### MLOps

<a href="https://github.com/passanthesham-sudo/MLOps"><img src="https://img.shields.io/badge/Python-MLOps-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"></a>

*MLOps labs: experiment tracking, data versioning and reproducible ML pipelines.*

[github.com/passanthesham-sudo/MLOps](https://github.com/passanthesham-sudo/MLOps)

----------------------------------------------------------------------------------------------------------------------

## Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-e16737?style=flat-square)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Lumerical](https://img.shields.io/badge/Lumerical-555555?style=flat-square)
![Meep](https://img.shields.io/badge/Meep_FDTD-555555?style=flat-square)
![gdsfactory](https://img.shields.io/badge/gdsfactory-555555?style=flat-square)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
