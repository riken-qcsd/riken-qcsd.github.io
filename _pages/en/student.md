---
title: "For Students"
permalink: /en/student/
lang: en
---

Our team aims to realize practical quantum computers by exploring desirable system and software designs for quantum computing. We first study the fundamentals of quantum computing and how today’s fault-tolerant quantum computers work, with the goal of enabling a broad, bird’s-eye understanding of the current landscape and future challenges. We then aim to contribute to the improvement and development of fault-tolerant quantum computers by introducing new ideas, methodologies, and implementations into overall system design and other critical components. Research topics are explored in collaboration with the supervisor based on each student’s interests and strengths, so that each student can work on a theme they feel genuinely motivated to pursue. The outcomes are first presented at domestic conferences, and then, depending on the content, submitted to physics journals and/or international conferences in computer science and related fields.

Many of our projects draw on ideas from computer architecture and software development. We welcome students who enjoy designing computer systems and testing their ideas in code. Through lectures and reading groups, you can learn the concepts in quantum computing and computer science that are relevant to your project.

Below are examples of research projects we have supervised or carried out with students. You will also find links to papers presented at conferences in Japan, software repositories, and press releases. For peer-reviewed papers in English, see [Publications](../publication/).

## Applying ideas for building efficient conventional computers to quantum computers
- Improving computational efficiency by parallelizing loop computations over superposition states: [QS6](https://ipsj.ixsq.nii.ac.jp/records/218777) (2022) **Best Presentation Award**
- Improving quantum computer efficiency by running multiple programs concurrently: [QS9](https://ipsj.ixsq.nii.ac.jp/records/226758) (2023) [QS14](https://ipsj.ixsq.nii.ac.jp/records/2001303) (2025) **Student Encouragement Award**
- Reducing the required device scale by placing infrequently used data in slower but more efficient memory: [QS11](https://ipsj.ixsq.nii.ac.jp/records/233693) (2024) **Best Presentation Award**
- Accelerating distributed quantum computing by overlapping communication and computation: [QS14](https://ipsj.ixsq.nii.ac.jp/records/2001242) (2025)
- Improving speed while maintaining accuracy by switching quantum error-correction methods depending on the situation: [QS17](https://ipsj.ixsq.nii.ac.jp/records/2008061) (2026)

## Streamlining internal processing in quantum computers using algorithms and data structures
- Efficiently managing locations affected by special quantum errors such as loss errors using a Fenwick tree: [QS5](https://ipsj.ixsq.nii.ac.jp/records/217649) (2022) **Best Presentation Award**
- Proposing a method to efficiently remove errors from imperfectly trained quantum generative models: [QS6](https://ipsj.ixsq.nii.ac.jp/records/218766) (2022) **Student Encouragement Award**
- Improving efficiency by precomputing part of error estimation and storing it in a lookup table: [QS7](https://ipsj.ixsq.nii.ac.jp/records/220420) (2022)
- Reproducing large-scale continuous-variable photonic quantum computing by combining small-scale photonic quantum computations: [QIT48](https://ken.ieice.org/ken/paper/20230530qCux/) (2023)
- Efficient execution by decomposing complex quantum-computing subroutines into products of smaller operations: [QIT48](https://ken.ieice.org/ken/paper/20230530VCuZ/) (2023)
- Reducing instruction scheduling to a 3D pathfinding problem and solving it as a graph problem: [QS8](https://ipsj.ixsq.nii.ac.jp/records/225055) (2023) **Student Encouragement Award**
- Accelerating error estimation by roughly identifying likely error locations in advance: [QS17](https://ipsj.ixsq.nii.ac.jp/records/2008062) (2026) **Student Encouragement Award**

## Safely designing quantum computing functionality and evaluating it quickly using supercomputers and programming
- Proposing a safe and efficient way to describe complex quantum operations defined recursively: [QS5](https://ipsj.ixsq.nii.ac.jp/records/217628) (2022)
- Enabling compilation of fault-tolerant quantum programs into primitive instructions: [QS6](https://ipsj.ixsq.nii.ac.jp/records/218776) (2022)
- Accelerating computations in a quantum error-correction simulator using Fugaku: [QS11](https://ipsj.ixsq.nii.ac.jp/records/233694) (2024) **Student Encouragement Award**

## Making cutting-edge theory implementable in realistic physical systems by designing concrete implementations and removing obstacles in advance
- Creating encoded quantum entanglement between two distant atomic ensembles: [QS7](https://ipsj.ixsq.nii.ac.jp/records/220418) (2022)
- Serializing quantum data to mitigate the impact of burst errors during communication: [QS8](https://ipsj.ixsq.nii.ac.jp/records/225054) (2023)
- Efficiently evaluating leakage errors (where qubit states leak out of the computational subspace) using tensor networks: [QS9](https://ipsj.ixsq.nii.ac.jp/records/226741) (2023) **Student Encouragement Award**
- Achieving error-tolerant communication under a speed mismatch between computation and communication: [QS11](https://ipsj.ixsq.nii.ac.jp/records/233695) (2024)
- Designing a basic instruction set for an architecture based on neutral atoms and HGP codes: [QS14](https://ipsj.ixsq.nii.ac.jp/records/2001213) (2025)

## Software for developing and controlling quantum computers
- [Qulacs](https://github.com/qulacs/qulacs) is a high-performance quantum circuit simulator that supports a wide range of research applications.
- [Quration](https://github.com/quration/quration) is a toolchain for writing and compiling quantum programs and estimating their runtime and resource requirements. [QS18](https://ipsj.ixsq.nii.ac.jp/records/2010275) (2026) **Best Presentation Award**
- We developed software to automate the calibration and control of superconducting qubits. [Related press release (in Japanese)](https://group.ntt/jp/newsrelease/2023/03/24/230324a.html)

## Press releases and commentary (in Japanese)
- Proposing a new quantum computer architecture separating memory and processors ---opening a path toward practical quantum computing with a highly portable, memory-efficient design--- ([Commentary page](https://group.ntt/jp/newsrelease/2025/03/04/250304a.html))
- What should future quantum computers aim for? ---Toward quantum advantage with practical impact--- ([Commentary page](https://group.ntt/jp/newsrelease/2024/05/14/240514b.html))
- Launch of a cloud service for Japan’s third domestically produced superconducting quantum computer installed at Osaka University ---building an environment to verify and improve domestic components and software to accelerate quantum computer development in Japan--- ([Commentary page](https://group.ntt/jp/newsrelease/2023/12/20/231220c.html))
- Launch of a “quantum computing cloud service” enabling the use of quantum computers ---public release of Japan’s first domestically produced superconducting quantum computer--- ([Commentary page](https://group.ntt/jp/newsrelease/2023/03/24/230324a.html))
- World’s first proposal of a quantum computer architecture resilient to burst errors ---realizing an error-correction mechanism that adapts to the operating conditions of a quantum computer--- ([Commentary page](https://group.ntt/jp/newsrelease/2022/09/30/220930a.html))
- Developing a method to suppress errors in both quantum computing hardware and algorithms ---proposing a general framework for improving operational accuracy--- ([Commentary page](https://group.ntt/jp/newsrelease/2022/07/06/220706a.html))
- World’s first development of a quantum error-correction method in a cryogenic environment enabling operations between logical qubits ---a major step toward practical large-scale quantum computers--- ([Commentary page](https://group.ntt/jp/newsrelease/2022/04/01/220401a.html))
- Developing technology to dramatically reduce the size of fault-tolerant quantum computers required for practical use ---world’s first proposal of a hybrid approach combining quantum error correction and error suppression--- ([Commentary page](https://group.ntt/jp/newsrelease/2022/03/18/220318a.html))
- Developing a quantum error-correction method in a cryogenic environment for superconducting quantum computers ---world’s first realization of a key technology for large-scale quantum computer development--- ([Commentary page](https://group.ntt/jp/newsrelease/2021/11/08/211108b.html))
