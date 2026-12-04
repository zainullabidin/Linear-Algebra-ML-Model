# Linear Algebra ML Model

A two-part academic project demonstrating practical applications of
Linear Algebra through numerical algorithms, optimization,
eigenvalue methods, dimensionality reduction and machine learning.

## Project Structure

| File | Description |
|---|---|
| `part A.ipynb` | Linear Regression |
| `part B.ipynb` | Rayleigh Quotient and Its Applications |
| `requirements.txt` | Python dependencies |

---

# Part A: Linear Regression

**Dataset:** Auto MPG

### Implemented Sections

- A1: Data Cleaning, One-Hot Encoding and Preprocessing
- A2: Normal Equations, Condition Numbers and Numerical Stability
- A3: Modified Gram-Schmidt QR Decomposition and Back Substitution
- A4: Batch Gradient Descent and Learning Rate Analysis
- A5: Model Comparison and Performance Evaluation
- A6: Residual Analysis, Orthogonality and Model Interpretation

### Part A Visualizations

- Predicted vs Actual MPG
- Residuals vs Predicted MPG

---

# Part B: The Rayleigh Quotient and Its Applications

**Dataset:** Wine Recognition Dataset from Scikit-learn

### B0: Dataset Preparation
- Dataset loading and exploration
- Feature standardization
- Covariance matrix construction

### B1: Properties of the Rayleigh Quotient
- Eigenvalue bounds
- Random unit-vector verification
- Quadratic accuracy near eigenvectors
- Stationary-point proof

### B2: Eigenvalue Algorithms
- Power Iteration
- Rayleigh Quotient Iteration (RQI)
- Convergence comparison and interpretation

### B3: PCA as Rayleigh Quotient Maximization
- Manual PCA implementation
- Eigenvalue-based principal components
- Comparison with Scikit-learn PCA

### B4: Fisher's Linear Discriminant
- Generalized Rayleigh Quotient
- Between-class and within-class scatter matrices
- Cholesky reduction
- Discriminant directions
- Comparison with Scikit-learn LDA

### B5: Spectral Partitioning of a Similarity Graph
- K-nearest-neighbour graph construction
- Graph Laplacian and quadratic form
- Positive semidefiniteness
- Fiedler vector and algebraic connectivity
- Graph partitioning and accuracy
- Comparison across different k values

### Part B Visualizations

1. `B1.2_rayleigh_histogram.png`
2. `B1.3_quadratic_accuracy.png`
3. `B2.3_eigenvalue_convergence.png`
4. `B3_manual_pca_projection.png`
5. `B4_pca_vs_lda_projection.png`
6. `B5.6_spectral_partition_pca.png`

---

# Technologies and Libraries

- Python 3.13+
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy-compatible numerical operations through NumPy
- Scikit-learn
- Jupyter Notebook
- IPykernel

# Installation

Create and activate a virtual environment.

### Windows

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

# Running the Project

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open and execute the notebooks independently:

1. `part A.ipynb`
2. `part B.ipynb`

Run all cells sequentially to reproduce the implementations,
numerical results and visualizations.

## Academic Context

**Project:** Linear Algebra ML Model

**Part A:** Linear Regression

**Part B:** The Rayleigh Quotient and Its Applications

The project demonstrates mathematical derivations, algorithm
implementation, numerical verification and practical applications
of Linear Algebra in machine learning.
