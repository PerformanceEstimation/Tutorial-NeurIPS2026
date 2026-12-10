# Performance Estimation Problems: NeurIPS 2026 tutorial

**Performance Estimation Problems: Computer-Aided and AI-Assisted Analysis and Design of First-Order Optimization Methods**

This repository contains the notebooks of the tutorial given at NeurIPS 2026 (Paris).

> [!IMPORTANT]
> **NeurIPS tutorial page:** https://neurips.cc/virtual/2026/loc/paris/137749
>
> **When and where:** Thursday, December 10, 2026, 15:00–18:00 (Paris time), Grand Amphithéâtre, NeurIPS 2026 Paris.

Performance estimation problems were introduced in 2014 by **Yoel Drori** and **Marc Teboulle**, see [1]. This tutorial mostly follows the formalism and developments from [2, 3]. The notebooks rely on the [PEPit](https://github.com/PerformanceEstimation/PEPit) package [4]. A friendly informal introduction to the topic is available in this [blog post](https://francisbach.com/computer-aided-analyses/).

## Notebooks

| Part | Notebook | Run it |
| :--- | :--- | :--- |
| 1. Motivating examples | [Are convex optimization curves convex?](1-Motivating_Examples/1_GD_curve_convexity.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PerformanceEstimation/Tutorial-NeurIPS2026/blob/main/1-Motivating_Examples/1_GD_curve_convexity.ipynb) |
| 1. Motivating examples | [Adaptive gradient descent: a six-step cycle](1-Motivating_Examples/2_Adaptive_GD_cycle.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PerformanceEstimation/Tutorial-NeurIPS2026/blob/main/1-Motivating_Examples/2_Adaptive_GD_cycle.ipynb) |
| 2. Primal PEPs and matching examples | [Numerical identification of worst-case examples](2-PrimalPEPs_and_matching_examples/demo_extract_worst_case_examples.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PerformanceEstimation/Tutorial-NeurIPS2026/blob/main/2-PrimalPEPs_and_matching_examples/demo_extract_worst_case_examples.ipynb) |
| 3. Dual PEPs and proofs | [Extracting a proof](3-DualPEPs_and_proofs/demo_extracting_a_proof.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PerformanceEstimation/Tutorial-NeurIPS2026/blob/main/3-DualPEPs_and_proofs/demo_extracting_a_proof.ipynb) |
| 4. Algorithm design | [Algorithm design](4-Algorithm_Design/demo_algorithm_design.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PerformanceEstimation/Tutorial-NeurIPS2026/blob/main/4-Algorithm_Design/demo_algorithm_design.ipynb) |
| 5. Going further | [Polyak steps: a family of PEPs](5-Going_further/demo_adaptive_stepsizes.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PerformanceEstimation/Tutorial-NeurIPS2026/blob/main/5-Going_further/demo_adaptive_stepsizes.ipynb) |

The notebooks run on Google Colab or locally with Python 3 and PEPit (`pip install pepit`). Parts 3 and 4 also use SymPy, and one optional section of part 3 uses PySR.

## Authors

- [**Aymeric Dieuleveut**](http://www.cmap.polytechnique.fr/~aymeric.dieuleveut/) (École Polytechnique, Institut Polytechnique de Paris)
- [**Adrien Taylor**](https://adrientaylor.github.io/) (Inria Grenoble, Laboratoire Jean Kuntzmann)

With the help of [**Baptiste Goujaud**](https://bgoujaud.github.io/), [**Daniel Berg Thomsen**](https://bergthomsen.com/) and **Weijia Wang**.

<p align="center">
  <a href="https://www.polytechnique.edu/"><img src="logos/X.png" alt="École Polytechnique, Institut Polytechnique de Paris" height="70" align="middle"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.inria.fr"><img src="logos/inria.png" alt="Inria" height="60" align="middle"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www-ljk.imag.fr/"><img src="logos/ljk.png" alt="Laboratoire Jean Kuntzmann" height="70" align="middle"></a>
</p>

## Funding

This project is co-funded by the European Research Council (ERC grants SEQUOIA 724063 and CASPER 101162889) and under the management of Agence Nationale de la Recherche (ANR-19-CHIA-0002-01/chaire SCAI and Hi!Paris and ANR-23-IACL-0008 PR[AI]RIE-PSAI). Views and opinions expressed are however those of the authors only.

<p align="center">
  <a href="https://erc.europa.eu/homepage"><img src="logos/EU.png" alt="Funded by the European Union, European Research Council" height="110" align="middle"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.hi-paris.fr/"><img src="logos/logo-hi-paris.png" alt="Hi! Paris" height="90" align="middle"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://anr.fr/"><img src="logos/anr.png" alt="Agence Nationale de la Recherche" height="60" align="middle"></a>
</p>

## License

Copyright © 2026 Aymeric Dieuleveut and Adrien Taylor. **All rights reserved.**

The content of this repository may be viewed and run for personal study. Any other use, including redistribution, reuse in courses or other tutorials, and derivative works, requires the prior written permission of the authors. See [LICENSE](LICENSE) for the full terms.

PEPit is a separate project, distributed under its own [MIT license](https://github.com/PerformanceEstimation/PEPit/blob/master/LICENSE).

## References

[1] Y. Drori, M. Teboulle (2014).
[Performance of first-order methods for smooth convex minimization: a novel approach](https://arxiv.org/pdf/1206.3209.pdf). Mathematical Programming 145(1–2), 451–482.

[2] A. Taylor, J. Hendrickx, F. Glineur (2017).
[Smooth strongly convex interpolation and exact worst-case performance of first-order methods](https://arxiv.org/pdf/1502.05666.pdf). Mathematical Programming, 161(1-2), 307-345.

[3] A. Taylor, J. Hendrickx, F. Glineur (2017).
[Exact worst-case performance of first-order methods for composite convex optimization](https://arxiv.org/pdf/1512.07516.pdf). SIAM Journal on Optimization, 27(3):1283–1313.

[4] B. Goujaud, C. Moucer, F. Glineur, J. Hendrickx, A. Taylor, A. Dieuleveut (2024).
[PEPit: computer-assisted worst-case analyses of first-order optimization methods in Python](https://arxiv.org/pdf/2201.04040.pdf). Mathematical Programming Computation 16, 337–367.
