# AMAC: Adaptive Maximal Clique for Cross-Density Point Cloud Registration

[![Conference](https://img.shields.io/badge/IROS-2026-blue)](https://iros2026.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## We are still developing this repository in improving efficiency and robustness. Please check back later for updates!

This repository contains the official C++ implementation of the paper **"AMAC: Adaptive Maximal Clique for Cross-Density Point Cloud Registration"**, accepted to **IROS 2026**.

The core of AMAC is a tuning-free, plug-and-play module for MAC-based point cloud registration pipelines. It replaces manually tuned, heuristic distance thresholds with a statistically grounded **Probabilistic Compatibility Model (PCM)** derived directly from physical sensor noise. Additionally, it introduces a **Density-based Refinement Strategy** to mathematically bound the graph size and prevent combinatorial explosion during the maximal clique search.

## Requirements

### Hardware
* Tested on modern INTEL CPUs (with AVX instruction sets enabled for better performance).

### System
* Tested on Windows 11 and Ubuntu 24.04.

### C++ Compiler
* Tested with GCC that supports **C++17** or later.

### Dependencies
* **PCL (Point Cloud Library)**: 1.12.0 or later (with AVX compilation flag enabled).
* **OpenBLAS**


## Installation

### 1. Install Dependencies
Please ensure PCL and OpenBLAS are correctly installed on your system. 
For PCL, you can refer to the [official PCL installation guide](https://pointclouds.org/downloads/) and follow the instructions for your platform.

### 2. Clone the Repository
```bash
git clone [https://github.com/JefferyXeom/AMAC.git](https://github.com/JefferyXeom/AMAC.git)
cd AMAC
```

### 3. Simply build the project
```bash
mkdir build && cd build
cmake ..
make 
```

## Tips in Code
### 1. C++ Standard (C++17)
Our code is strictly written using the C++17 standard. If you want to compile it, please make sure your compiler supports C++17 or later.
However, we only utilize a few C++17 specific features. You can easily backport it to C++14 by removing or modifying the following:

* Inline variables: Mostly used for cross-file references. There are standard replacements in lower standards.

* [[nodiscard]]: Used for functions that return a value that should not be ignored. Can be safely removed.

### 2. Evaluation Blocks
Throughout the source code, you will find specific sections bounded by the following comments:

```C++
//---------------------------- Evaluation part ----------------------------
...
// -------------------------------------------------------------------------
```
These blocks are for evaluation purposes only. They rely on ground-truth poses to compute registration errors and metric tracking. They are completely irrelevant to the core AMAC algorithm itself. You can safely remove or comment out these blocks if you want to deploy the code in real-world applications without ground-truth data.

## Citation
If you find this code or our paper useful in your research, please consider citing:

```bibtex
@inproceedings{amac2026,
  title={AMAC: Adaptive Maximal Clique for Cross-Density Point Cloud Registration},
  author={Jiarui Xu, senzi luo, Qingliang ZHOU, Lingming ZHANG, Wen Li, Chunjing Li, Xiangqian Lu, Hong Zhang, Li He},
  booktitle={IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)},
  year={2026}
}
```

## Acknowledgements & References
This implementation is built upon and inspired by several excellent open-source works in the MAC family. We sincerely thank the authors for their contributions to the community:

Zhang et al., MAC: 3D Registration with Maximal Cliques (CVPR 2023)

Zhang et al., MAC++: Going Further with Maximal Cliques for 3D Registration (3D Vision 2025)

Zhang et al., FastMAC: Stochastic Spectral Sampling of Correspondence Graph (CVPR 2024)