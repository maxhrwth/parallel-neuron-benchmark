# Integration and Benchmarking of Neuron Models
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![OpenMP](https://img.shields.io/badge/OpenMP-312E81?style=for-the-badge&logo=openmp&logoColor=white)

> [!IMPORTANT]
> ## Disclaimer
> This repository contains the documentation of my contributions to current, unpublished work on the [RELeARN framework](https://github.com/tuda-parallel/RELeARN) [1]. Due to its unpublished nature, the source code is not included. The project itself was done as a joint effort by Pierre Becker and [Maximilian Horwath](https://github.com/maxhrwth) within the lab *Parallel Programming Technology*, organized by the [High-Performance Computing Lab](https://www.hpclab.tu-darmstadt.de/) at the Technical University of Darmstadt and supervised by [Marvin Kaster](https://www.hpclab.tu-darmstadt.de/laboratory/team/kaster/kaster.html). The repository showcases the final results achieved through our collaborative work.

## Overview
RELeARN (REwiring of LARge-scale Neural networks) is a scalable simulator for structural plasticity in the human brain. While previous work achieved simulations with network sizes of $10^9$ neurons [1], reaching the scale of the human brain ($\approx 10^{11}$) while preserving biological accuracy remains a challenge. Therefore, the objective of this project was to extend the framework with a range of single-neuron models (from simple to complex) to be able to explore them, both from a computational and biological perspective, in future work. All experiments were conducted on the high-performance computer Lichtenberg II at TU Darmstadt.

Key aspects of this project include:
* **Integration**: Research and implementation of seven single-neuron models.
* **Benchmarking**: Analyzing runtimes across sequential, multi-core (OpenMP), and massively parallel (CUDA) environments.

Please see the [full lab report](docs/Report.pdf) for detailed information or the [presentation](docs/Presentation.pdf) for a visual overview.

## My Contributions
* **Research**: Researched a selection of single-neuron models, specifically: Hodgkin-Huxley, Exponential Integrate-and-Fire, and Quadratic Integrate-and-Fire. Defined model and simulation parameters.

* **Implementation**: Created implementations for CPU-based simulations as well as CUDA kernels for massively parallel simulations on the GPU. Added the implementations to the existing modular code design.

* **Performance Analysis**: Conducted micro-benchmarks using [Google Benchmark](https://github.com/google/benchmark) to analyze runtimes and scaling behavior across sequential, multi-core (OpenMP), and massively parallel (CUDA) environments.

* **Quality Assurance**: Ensured code reliability by extending the existing unit-test framework for the newly integrated models using [GoogleTest](https://github.com/google/googletest).

* **Bottleneck Identification**: Identified a multi-core scaling limitation within the framework's pre-existing logic for recording firing events.

* **Communication**: Co-authored the final laboratory report and presentation.

## Implemented Models
In collaboration, we implemented seven new models, while respecting the modular architecture of the framework at all times. My primary focus was on the bolded entries. The * denotes models which were already integrated before this work. In conclusion, RELeARN now includes a wide range of single-neuron models, reaching from computationally simple to expensive and from biologically simplified to accurate.

<div align="center">

| Models| |
| ------------- | ------------- |
| Perfect Integrate-and-Fire | **Exponential Integrate-and-Fire** |
| Leaky Integrate-and-Fire | Adaptive Exponential Integrate-and-Fire* |
| **Quadratic Integrate-and-Fire** | Hindmarsh-Rose |
| Izhikevich* | Morris-Lecar |
| FitzHugh-Nagumo* | **Hodgkin-Huxley** |

</div>

## Key Benchmarking Results
**Benchmarking Setup**:
* **Workload**: $1,024,000$ neurons
* **Metric**: Average wall clock time across 50 iterations
* **Hardware**: Intel Xeon Platinum 8260 and NVIDIA Tesla V100-PCIE-32GB
* **Compared Instances**: Sequential, Multi-core (OpenMP, 48 cores), Massively parallel (CUDA)
___
**Model Comparison**: Confirmed that mathematical complexity generally translates into computational effort by increasing the number of operations. However, specific models, like the Exponential Integrate-and-Fire or Morris-Lecar, show that expensive operations (e.g., hyperbolic or exponential functions) can significantly increase runtimes despite being mathematically less complex.
    <details>
    <summary>Plot Model Comparison</summary>
    <img src="imgs/baseline.png">
    </details>

**GPU Speedups**: Achieved speedups of up to 3916.0x (QIF model) using CUDA, compared to the sequential CPU baseline.
    <details>
    <summary>Plot GPU Speedups</summary>
    <img src="imgs/speedup_cuda.png">
    </details>

**Scaling behavior**: The GPU implementation demonstrated an improved scaling behavior with the lowest relative growth factor as the workload increased, compared to sequential and multi-core runs. While all versions scaled linearly, the GPU's performance remained the most robust for large-scale simulations.
    <details>
    <summary>Plot Scaling behavior</summary>
    <img src="imgs/scaling_analysis.png">
    </details>

## Repository Structure
```text
.
├── docs/       # Full lab report and presentation
├── imgs/       # Benchmark plots
└── README.md
```
## 🔗 References
[1] Rinke, S., Butz-Ostendorf, M., Hermanns, M.A., Naveau, M., and Wolf, F. (2018). A Scalable Algorithm for Simulating the Structural Plasticity of the Brain. Journal of Parallel and Distributed Computing, 120, Pages 251–266.