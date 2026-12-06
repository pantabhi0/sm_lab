# Simulation and Modeling Laboratory

A coursework repository for the **Simulation and Modeling** lab. Each laboratory exercise is maintained as a self-contained Jupyter notebook containing the relevant theory, Python implementation, results, discussion, and conclusion.

**Submitted by:** Abhishek Pant  
**Roll No.:** 079BCT006

---

## Overview

This repository documents the laboratory work completed as part of the Simulation and Modeling course. The exercises explore how real-world continuous systems can be represented mathematically, solved numerically, and analyzed computationally.

The simulations use **ordinary differential equations (ODEs)** and the **explicit Euler method**, implemented in Python with **NumPy** for numerical computation and **Matplotlib** for visualization. Topics covered across the labs include chemical reaction kinetics, industrial process simulation, pharmacokinetics, and other continuous-time systems.

Each lab is organized in its own numbered directory and is intended to be read and executed as a notebook.

---

## Lab Index

| Lab | Topic | Notebook |
| :-- | :---- | :------- |
| 01 | Simulation of Chemical Reaction | [`lab_1/main.ipynb`](lab_1/main.ipynb) |

> Additional labs will be added to this repository as the course progresses.

---

## Tools and Technologies

| Tool | Purpose |
| :--- | :------ |
| Python 3.14+ | Programming language |
| NumPy | Numerical computation and time-step generation |
| Matplotlib | Plotting and visualization |
| Jupyter Notebook / JupyterLab | Interactive notebook environment |
| uv | Dependency management and environment setup |

---

## Getting Started

### Prerequisites

- Python 3.14 or later
- [uv](https://docs.astral.sh/uv/) (recommended) or `pip`
- Jupyter Notebook, JupyterLab, or VS Code with the Jupyter extension

### Setup

Clone the repository and install the dependencies from the project root:

```bash
git clone https://github.com/pantabhi0/sm_lab.git
cd sm_lab
uv sync
```

If you prefer `pip`, install the required packages directly:

```bash
pip install numpy matplotlib jupyter
```

---

## Running a Lab

1. Move into the directory of the lab you want to run:

   ```bash
   cd lab_1
   ```

2. Launch the notebook:

   ```bash
   jupyter lab main.ipynb
   ```

3. Run the cells from top to bottom.

Any data files produced by the notebook will be created in the current lab directory. Re-running a notebook overwrites its previously generated output files.

---

## Notes

- The notebooks are designed to be self-contained: the supporting theory, model equations, coded solution, and interpretation of results are all included within each notebook.
- The generated data files are included for reference; they can be regenerated at any time by running the corresponding notebook.

---

**Abhishek Pant**  
Roll No.: 079BCT006
