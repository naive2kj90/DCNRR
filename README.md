# DCNRR: Domain Crossover Non-Rigid Registration

Official implementation of  
**"Domain Crossover Non-Rigid Registration for 3D Human Meshes"**  
ACM Multimedia (MM) 2025

---

## Overview

DCNRR is a scan-to-scan non-rigid registration framework designed for dynamic and incomplete 3D human meshes.  
Unlike conventional proximity-driven ICP-based methods, DCNRR bridges 2D image space and 3D mesh space through domain crossover.

---

## Framework

<p align="center"> <img src="images/fig_framework.png" width="90%"> </p>

DCNRR consists of three stages:

1. **Multi-View Projection**
2. **Hierarchical Non-Rigid Registration**
3. **Topology-Consistent Completion**

---

## Installation

```bash
git clone https://github.comnaive2kj90/DCNRR.git
cd DCNRR
pip install -r requirements.txt
```

---

## Citation

If you find this work useful, please cite:

```bibtex
@inproceedings{lee2025dcnrr,
  title={Domain Crossover Non-Rigid Registration for 3D Human Meshes},
  author={Lee, Kyungjune and Kim, Seongjean and Tong, Hoseok and Lee, Hyuksang and Lee, Seongmin and Lin, Weisi and An, Ping and Lee, Sanghoon},
  booktitle={Proceedings of ACM Multimedia (MM)},
  year={2025}
}
```

---

## License

This project is released for academic research purposes only.  
Please contact the authors for commercial use.

---

## Contact

Kyungjune Lee  
Yonsei University  
Email: naive2kj90@yonsei.ac.kr
