# Introduction to Quantum Computing: CA2 Term Work

**Semester III, Department of Computer Engineering, DBATU**

**Name:** *Ansh Deepak Sayare*  
**PRN :** *2503033111905063*

## Experiments

|No.|Title|Notebook|
|-|-|-|
|1|Single-qubit computing|[Experiment\_1\_Single\_Qubit.ipynb](Experiment_1_Single_Qubit.ipynb)|
|2|Multi-qubit computing|[Experiment\_2\_Multi\_Qubit.ipynb](Experiment_2_Multi_Qubit.ipynb)|

## Experiment 1: Single-qubit computing

**Aim:** Prepare, transform, measure and visualise single-qubit states.

Four states are prepared from |0⟩, shown on the Bloch sphere and measured in the Z and X bases.

|Gates|Final state|Bloch direction|P(0) in Z|P(0) in X|
|-|-|-|-|-|
|None|\|0⟩|+Z|1|½|
|X|\|1⟩|−Z|0|½|
|H|\|+⟩|+X|½|1|
|H → Z|\|−⟩|−X|½|0|

**Result:** The observed counts agree with these predictions within sampling variation. |+⟩ and |−⟩ look alike in the Z basis but give opposite outcomes in the X basis, where their relative phase becomes observable.

## Experiment 2: Multi-qubit computing

**Aim:** Compare a product state, the Bell state |Φ⁺⟩ and an incoherent mixture of |00⟩ and |11⟩.

|Preparation|Agreement rate in ZZ|Agreement rate in XX|
|-|-|-|
|Product state|0.509|0.500|
|Bell state \|Φ⁺⟩|1.000|1.000|
|Incoherent mixture|1.000|0.505|

**Result:** The Bell state cannot be factorised into two single-qubit states, so it is entangled. It matches the mixture in ZZ, but the XX measurement tells them apart.

## Tools

* Python
* Qiskit and Qiskit Aer (ideal simulator)
* Matplotlib
* Jupyter Notebook

Each measurement setting uses 1,024 shots (the mixture uses 512 shots per branch, pooled). A fixed random seed is used for reproducibility.

## How to run

The notebooks already contain their outputs. To run them again:

```bash
pip install qiskit qiskit-aer matplotlib pylatexenc notebook
jupyter notebook
```

Open a notebook and select **Run All**. Google Colab can also be used.

