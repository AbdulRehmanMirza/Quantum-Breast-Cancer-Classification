# Quantum Breast Cancer Classification

**Comparative analysis of quantum and classical machine learning models**

LUMS Quantum Computing Research Internship | Abdul Rehman Mirza

![Python](https://img.shields.io/badge/Python-ML-3776AB)
![Qiskit](https://img.shields.io/badge/Qiskit-Quantum%20ML-6929C4)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-Classical%20ML-F7931E)

This research-oriented project benchmarks two- and four-qubit quantum neural networks (QNNs), a quantum-kernel support vector classifier, and classical machine learning models on breast cancer classification data.

The objective is to investigate how competitively small quantum circuits perform against classical baselines under the same data and feature constraints.

> Educational, simulation-based research benchmark. This project is not a clinically validated diagnostic system or evidence of quantum advantage.

## Methodology

[Open the project notebook](quantum_breast_cancer_classification.ipynb) · [Recorded results](results/breast_cancer_metrics.csv)

The project uses the Wisconsin Diagnostic Breast Cancer dataset bundled with scikit-learn (569 samples, 30 features). It compares 2- and 4-qubit QNNs with logistic regression, multilayer perceptrons, and support-vector classifiers.

**Experimental workflow**

1. Stratified 70/30 split (random state 42); randomly select 200 samples from the training partition (seed 0) and retain all 171 test samples, including 64 malignant cases.
2. Standardize features, reduce them to 2 or 4 dimensions with PCA, and scale to rotation angles. Fit all transformations on the training data only.
3. Encode features with angle encoding and data re-uploading across three layers of trainable Ry/Rz rotations and neighboring CX entanglement gates (12 parameters for 2 qubits; 24 for 4 qubits).
4. Optimize mean squared error using COBYLA (300 evaluations maximum) with a Pauli-Z expectation value readout from the final qubit. Use the sign of that value to classify samples.
5. Compare with classical baselines on the same PCA features and train/test samples; compare a four-qubit quantum fidelity kernel using a ZZ feature map with an RBF SVC. Report accuracy, malignant recall, false negatives and false positives.

![Two-qubit QNN circuit from the original notebook](assets/two_qubit_circuit.png)

### Results

![Accuracy and malignant recall comparison from saved experiments](assets/model_comparison.png)

| Model | Accuracy | Malignant recall | False negatives |
|---|---:|---:|---:|
| Logistic regression (4 features) | **95.3%** | **87.5%** | 8 |
| MLP (4 features) | **95.3%** | **87.5%** | 8 |
| Classical RBF SVC (4 features) | 94.7% | 87.5% | 8 |
| QNN (2 qubits) | 93.6% | 84.4% | 10 |
| QNN (4 qubits) | 92.4% | 82.8% | 11 |
| Logistic regression (2 features) | 92.4% | 81.2% | 12 |
| MLP (2 features) | 92.4% | 81.2% | 12 |
| Quantum kernel SVC (4 qubits) | 68.4% | 40.6% | 38 |

The 2-qubit QNN is competitive with the two-feature classical baselines on this split, but the four-feature classical models perform best. The quantum kernel performed considerably worse. Repeating training across three initialization seeds gave 93.6% ± 0.0% (2 qubits) and 91.0% ± 1.5% (4 qubits). These are saved notebook outputs, not independently reproduced measurements.

![Saved confusion matrices](assets/confusion_matrices.png)

## Reproduce the experiment

The dataset is bundled with scikit-learn; no external download, IBM Quantum API token or hardware access is needed. From the repository root, create a virtual environment with a compatible Python version (the recorded notebook used Python 3.14):

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Or on Linux/macOS:

```bash
source .venv/bin/activate
```

Install dependencies and start JupyterLab:

```bash
python -m pip install -r requirements.txt
python -m jupyter lab
```

Open [the notebook](quantum_breast_cancer_classification.ipynb) and run cells in sequence. QNN optimization, quantum kernel matrix construction, and repeated-seed training can take several minutes or longer depending on your machine. The saved output figures and metrics are included for reference.

The requirements reflect available recorded Qiskit package versions; other packages are not fully pinned. This package was checked structurally, but its dependency installation and experimental results have not been independently rerun.

## Key findings

- The 2-qubit QNN attained 93.6% accuracy and 84.4% malignant recall in this experiment.
- Increasing qubits/features did not improve QNN performance on this run.
- Four-feature classical logistic regression and MLP achieved 95.3% accuracy and 87.5% malignant recall.
- The quantum-kernel SVC underperformed substantially.
- Three initialization seeds assess optimization variability on one split, not generalization across independent splits.

## Limitations and future research

- Evaluate on repeated stratified splits and additional datasets.
- Report confidence intervals and investigate sensitivity to PCA dimension and circuit depth.
- Compare against tuned classical nonlinear models and investigate the computational cost of both approaches.
- Assess simulated noise and real-hardware execution as separate future experiments; no hardware performance is claimed here.

## Acknowledgments

This project was undertaken during the Quantum Computing Research Internship at Lahore University of Management Sciences (LUMS), instructed by Dr. Muhammad Faryad. Credit for internship-provided teaching material and notebook scaffolding remains with the original authors. The dataset is the Wisconsin Diagnostic Breast Cancer dataset available through scikit-learn.

Keep the repository private until permission to distribute any course-provided material has been confirmed. No blanket open-source license is claimed for that material.

**Author / participant:** [Abdul Rehman Mirza](https://github.com/AbdulRehmanMirza)
