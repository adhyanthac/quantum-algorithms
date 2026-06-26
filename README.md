# 🔬 Quantum Algorithms

Implementations of quantum algorithms using [Qiskit](https://qiskit.org/) and simulated on [Qiskit Aer](https://github.com/Qiskit/qiskit-aer). Written as part of **MATH 489 – Quantum Computing** at Texas A&M University.

---

## 📁 Contents

| Notebook | Algorithm | Description |
|---|---|---|
| [`shor_algo.ipynb`](shor_algo.ipynb) | Shor's Algorithm | Factors N = 85 using quantum period-finding |
| [`deutsch_problem.ipynb`](deutsch_problem.ipynb) | Deutsch's Algorithm | Determines if a 1-bit function is constant or balanced |

---

## ⚛️ Shor's Algorithm — `shor_algo.ipynb`

### Overview

[Shor's Algorithm](https://en.wikipedia.org/wiki/Shor%27s_algorithm) is a quantum algorithm for integer factorization that runs in **polynomial time** — exponentially faster than the best known classical algorithms. It poses a significant theoretical threat to RSA encryption, which relies on the classical hardness of factoring large numbers.

This implementation factors **N = 85** (= 5 × 17) using two test bases: **b = 13** and **b = 12**.

---

### How It Works

The algorithm has two phases:

#### 1. Classical Pre-Computation
Pick a random integer `b` where `1 < b < N`. If `gcd(b, N) ≠ 1`, we've accidentally found a factor — done. Otherwise, proceed to the quantum phase.

#### 2. Quantum Period-Finding

The heart of Shor's algorithm is finding the **period `r`** of the function:

```
f(x) = b^x mod N
```

That is, the smallest `r` such that `b^r ≡ 1 (mod N)`. Once we have `r`, the factors of `N` can be recovered classically as:

```
gcd(b^(r/2) ± 1, N)
```

The quantum circuit is built in three stages:

**a) Register Initialization**
- **Counting register** (`L = ⌈log₂N⌉ = 7` qubits): Put into uniform superposition via Hadamard gates.
- **Target register** (`L = 7` qubits): Initialized to `|1⟩` by applying an X gate to the lowest qubit.

Total circuit: **14 qubits**.

**b) Modular Exponentiation (Quantum Oracle)**

A sequence of **controlled-unitary gates** encode the map `|x⟩|1⟩ → |x⟩|b^x mod N⟩` into the circuit. Each controlled gate applies multiplication by `b` modulo `N`, implemented as a **permutation matrix**. Successive gates square the base (`b → b² → b⁴ → ...`) for efficiency — this is the quantum speedup trick.

**c) Inverse Quantum Fourier Transform (IQFT)**

The IQFT is applied to the counting register to convert the phase information (encoded by the oracle) back into a **measurable frequency**, which is related to the period `r` via the **continued fraction algorithm**.

Finally, the counting register is measured. The dominant measurement outcomes correspond to integer multiples of `2^L / r`, which lets us extract the period.

---

### Results — Measurement Histograms

#### b = 13: `b13.png`

![Shor's Algorithm – b=13](b13.png)

This histogram shows measurements from simulating the circuit with base **b = 13** (`shots = 144`). The four dominant peaks are:

| Bitstring | Decimal | Fraction of 2⁷ = 128 | Approximate period |
|---|---|---|---|
| `0000000` | 0 | 0/4 | — |
| `0100000` | 32 | 1/4 | r ≈ 4 |
| `1000000` | 64 | 2/4 | r ≈ 4 |
| `1100000` | 96 | 3/4 | r ≈ 4 |

The four near-equal peaks (counts ≈ 41, 31, 37, 35) cluster at multiples of **128 / 4 = 32**, strongly indicating a period of **r = 4**. Indeed, `13⁴ mod 85 = 28561 mod 85 = 1` ✓

Using r = 4:
```
gcd(13² - 1, 85) = gcd(168, 85) = 17
gcd(13² + 1, 85) = gcd(170, 85) = 85/gcd → 5
```
Factors found: **5 and 17** ✓

---

#### b = 12: `b12.png`

![Shor's Algorithm – b=12](b12.png)

This histogram shows measurements with base **b = 12** using a reduced counting register (`n = L` instead of `n = 2L`) for efficiency, as suggested by a classmate (Shri). With fewer qubits, the QFT resolution is lower, resulting in a **spread of outcomes** across 16 states rather than 4 sharp peaks.

Despite the noise, the measurements still cluster near multiples of `128 / r`. The period can still be extracted using the **continued fractions** algorithm on the most probable measurement outcomes.

> **Note:** Using `n = 2L` qubits in the counting register (as specified in the standard algorithm) provides higher precision and cleaner peaks at the cost of more computation. The `n = L` version trades precision for speed.

---

### Dependencies

```
qiskit
qiskit-aer
numpy
matplotlib
```

---

## 🔮 Deutsch's Algorithm — `deutsch_problem.ipynb`

### Overview

[Deutsch's Algorithm](https://en.wikipedia.org/wiki/Deutsch%E2%80%93Jozsa_algorithm) solves the following problem with a **single query** to a black-box (oracle):

> Given a function `f: {0,1} → {0,1}`, determine whether `f` is **constant** (`f(0) = f(1)`) or **balanced** (`f(0) ≠ f(1)`) — using only one call to `f`.

Classically, you need **2 queries** (try both inputs). Deutsch's algorithm does it in **1 query**, demonstrating a provable quantum speedup.

---

### How It Works

The circuit implements:

```
(H ⊗ I) · U_f · (I ⊗ Z) · (I ⊗ H) · (H ⊗ I) |0⟩|0⟩
```

Step by step:
1. Apply **H to qubit 0** (input register) → uniform superposition
2. Apply **H to qubit 1** (ancilla) → phase kickback setup
3. Apply **Z to qubit 1** → phase adjustment
4. Apply the **oracle U_f** (black-box)
5. Apply **H to qubit 0** → interfere
6. **Measure qubit 0**: outcome `0` → constant, outcome `1` → balanced

---

### The Four Oracles

| Oracle | Function | Type | Measurement |
|---|---|---|---|
| `U_f(x) = 0` | Identity (do nothing) | Constant | `0` |
| `U_f(x) = 1` | Flip ancilla (X gate) | Constant | `0` |
| `U_f(x) = x` | CNOT (controlled-X) | Balanced | `1` |
| `U_f(x) = NOT x` | CNOT + X on ancilla | Balanced | `1` |

The algorithm correctly identifies all four cases in **a single shot** — no probability, no ambiguity.

---

### Dependencies

```
qiskit
qiskit-aer
matplotlib
```

---

## 🚀 Future Work

The following algorithms are planned for implementation:

- **Grover's Algorithm** — Quantum search algorithm achieving quadratic speedup over classical unstructured search (`O(√N)` vs `O(N)`)
- **VQE (Variational Quantum Eigensolver)** — Hybrid quantum-classical algorithm for estimating ground state energies, with applications in quantum chemistry
- **QAOA (Quantum Approximate Optimization Algorithm)** — Variational algorithm for combinatorial optimization problems such as MaxCut

---

## 📚 References

- Shor, P. W. (1994). *Algorithms for quantum computation: Discrete logarithms and factoring*. FOCS '94.
- Nielsen, M. A. & Chuang, I. L. (2010). *Quantum Computation and Quantum Information*. Cambridge University Press.
- [Qiskit Documentation](https://docs.quantum.ibm.com/)


