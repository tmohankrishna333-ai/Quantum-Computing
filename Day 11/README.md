# QAOA – Quantum Approximate Optimization Algorithm

> A Hybrid Quantum-Classical Method for Combinatorial Optimization.

This repository summarizes the key concepts of the **Quantum Approximate Optimization Algorithm (QAOA)**. It includes a visual infographic and worked examples (weighted graph and Max-Cut). It is intended as study and presentation material for university-level quantum computing.

---

## Table of Contents

1. [What QAOA Does](#1-what-qaoa-does)
2. [Core Algorithm Flow](#2-core-algorithm-flow)
3. [QAOA Components](#3-qaoa-components)
4. [Practical Application: Smart Grid Optimization](#4-practical-application-electricity-distribution-and-smart-grid-optimization)
5. [Graph Theory and Weighted Graph Example](#5-graph-theory-and-weighted-graph-example)
6. [Max-Cut Example](#6-max-cut-example)
7. [Key Takeaway](#key-takeaway)
8. [Verify the Max-Cut Example in Python](#verify-the-max-cut-example-in-python)
9. [Repository Structure](#repository-structure)
10. [References](#references)

---

## 1. What QAOA Does

QAOA is a **variational hybrid quantum algorithm**. A parameterized quantum circuit proposes candidate solutions, and a classical computer tunes the circuit parameters to search for **near-optimal solutions** to combinatorial optimization problems.

It suits problems of the form: *"Which discrete choice (0 or 1 for each variable) gives the lowest cost?"*

---

## 2. Core Algorithm Flow

| Step | Description |
|:---:|---|
| 1 | Define the objective (cost) function. |
| 2 | Prepare the initial state with Hadamard gates: `|+⟩^⊗n`. |
| 3 | Apply the cost unitary: `U_C(γ) = exp(-iγH_C)`. |
| 4 | Apply the mixer unitary: `U_M(β) = exp(-iβH_M)`. |
| 5 | Measure the quantum circuit (many shots). |
| 6 | Evaluate the results classically, estimating `⟨H_C⟩`. |
| 7 | Update `γ` and `β` using a classical optimizer. |
| 8 | Repeat for `p` layers until a good solution is obtained. |

The state prepared after `p` layers is:

```
|γ, β⟩ = U_M(β_p) U_C(γ_p) ··· U_M(β_1) U_C(γ_1) |+⟩^⊗n
```

The classical optimizer minimizes `⟨γ, β| H_C |γ, β⟩`.

```mermaid
flowchart LR
    A[Define cost function] --> B[Prepare state with H gates]
    B --> C["Cost unitary U_C(γ)"]
    C --> D["Mixer unitary U_M(β)"]
    D --> E[Measure]
    E --> F[Classical evaluation]
    F --> G[Optimizer updates γ, β]
    G -->|repeat, p layers| C
```

---

## 3. QAOA Components

| Component | Role |
|---|---|
| **Cost Hamiltonian (H_C)** | Encodes the objective function and constraints. Its lowest-energy state is the optimal solution. |
| **Mixer Hamiltonian (H_M)** | Explores different candidate solutions. A common choice is `H_M = Σ X_i`. |
| **Parameters (γ, β)** | Variational parameters, tuned by a classical optimizer. |
| **Layers (p)** | Number of alternating cost and mixer operations. Larger `p` gives a better approximation but a deeper circuit. |

---

## 4. Practical Application: Electricity Distribution and Smart Grid Optimization

QAOA can help to:

- Choose **power station activation** (on / off).
- **Minimize electricity distribution costs**.
- **Balance electricity supply and demand**.

### QAOA mapping

| QAOA Element | Smart-Grid Meaning |
|---|---|
| Decision variables | Qubit `x_i ∈ {0,1}`: station *i* off / on |
| Cost Hamiltonian | Operating + transmission cost, plus a penalty for supply–demand mismatch |
| Mixer | X-rotations flip station states to explore plans |
| Measurement | Bitstring (e.g. `10`) = activation plan |

---

## 5. Graph Theory and Weighted Graph Example

Graph theory models **relationships and network connections**. Nodes are entities, and weighted edges are costs, distances or capacities.

**Applications:** shortest delivery route, fastest delivery route, network optimization.

### Example graph (nodes A, B, C, D)

| Edge | Weight |
|:---:|:---:|
| A–B | 4 |
| A–C | 2 |
| A–D | 1 |
| B–C | 3 |
| B–D | 5 |
| C–D | 6 |

### Weighted adjacency matrix W

|   | A | B | C | D |
|:-:|:-:|:-:|:-:|:-:|
| **A** | 0 | 4 | 2 | 1 |
| **B** | 4 | 0 | 3 | 5 |
| **C** | 2 | 3 | 0 | 6 |
| **D** | 1 | 5 | 6 | 0 |

`W_ij` is the weight of edge `(i, j)`.

---

## 6. Max-Cut Example

**Max-Cut** divides the nodes into two groups so that the total weight of edges *crossing* between the groups is **maximized**.

- **Group 1:** A, D
- **Group 2:** B, C
- **Cut edges:** A–B (4), A–C (2), D–B (5), D–C (6)
- **Total cut weight:** 4 + 2 + 5 + 6 = **17**
- **Uncut edges:** A–D (1), B–C (3)

Cost function to maximize:

```
C = Σ_(i,j) w_ij · (1 − Z_i Z_j) / 2
```

Result bitstring: `A=0, B=1, C=1, D=0`. This is the maximum cut for this graph.

---

## Key Takeaway

> **QAOA combines quantum exploration and classical parameter optimization to find good approximate solutions.**

Applications: smart-grid allocation, route optimization, scheduling, Max-Cut.

---

## Verify the Max-Cut Example in Python

A brute-force check of the example above (no quantum libraries needed):

```python
from itertools import product

W = {("A","B"):4, ("A","C"):2, ("A","D"):1,
     ("B","C"):3, ("B","D"):5, ("C","D"):6}
nodes = ["A", "B", "C", "D"]

best = max(
    (sum(w for (i, j), w in W.items() if bits[nodes.index(i)] != bits[nodes.index(j)]), bits)
    for bits in product([0, 1], repeat=4)
)
print(best)  # (17, (0, 1, 1, 0)); the complement (1, 0, 0, 1) gives the same cut
```

---

## Repository Structure

```
.
├── README.md                  # Key concepts summary (this file)
├── qaoa-infographic.html      # 16:9 educational infographic (open in a browser)
└── images/                    # (optional) exported PNG/PDF of the infographic
```

### Viewing the infographic

Open `qaoa-infographic.html` in any modern browser. It scales to the window. For a LinkedIn or slide image, view it full-screen and take a screenshot, or print to PDF.

---

## References

- E. Farhi, J. Goldstone, S. Gutmann, *A Quantum Approximate Optimization Algorithm*, arXiv:1411.4028 (2014).
- K. Blekos et al., *A Review on Quantum Approximate Optimization Algorithm and its Variants*, Physics Reports (2024).
- Qiskit documentation and tutorials on QAOA: <https://qiskit.org>

---

## License

Released for educational use. Add your preferred license (e.g. MIT) before publishing.
