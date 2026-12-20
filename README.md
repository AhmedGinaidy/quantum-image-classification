# Quantum image classification on MNIST

A four-qubit variational quantum classifier (VQC) and a radial basis function support vector machine (SVM) each classified 799 of 800 test images correctly. Both missed the same narrow zero. The experiment uses Qiskit's exact CPU statevector simulation.

## Start here

1. Clone this repository or extract its ZIP file. Open the folder containing `requirements.txt`.
2. Read [the four-page report](Project_Report.pdf) or view [the slides](Presentation.pdf) with [Egyptian Arabic speaker notes](Speaker_Notes_AR.md). [The executed notebook](Quantum_MNIST.ipynb) includes the implementation, diagrams, results and a live demonstration.
3. For the demo, run the notebook in order. In section 8, try `demonstrate(0)`, `demonstrate(1)` and `demonstrate(694)`. The last example is the shared error, original MNIST test row 9879. All indices are zero-based.

![The selected three-block Qiskit circuit with four inputs, 12 trainable angles and a readout on qubit 0](results/selected_circuit.png)

## Run on Windows

Use 64-bit CPython 3.12 and open PowerShell in the extracted folder. These commands use the standard per-user Python installation. If Python is installed elsewhere, substitute the full path to its executable in the first command.

```powershell
& "$env:USERPROFILE\AppData\Local\Programs\Python\Python312\python.exe" -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\jupyter-execute.exe --timeout=240 --output=Reproduced Quantum_MNIST.ipynb
```

To use the interactive demonstration, install and start JupyterLab in the same environment.

```powershell
.\.venv\Scripts\python.exe -m pip install jupyterlab
.\.venv\Scripts\python.exe -m jupyterlab Quantum_MNIST.ipynb
```

## Run on Linux or macOS

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/jupyter-execute --timeout=240 --output=Reproduced Quantum_MNIST.ipynb
.venv/bin/python -m pip install jupyterlab
.venv/bin/python -m jupyterlab Quantum_MNIST.ipynb
```

In JupyterLab, select the Python kernel from the environment above, then choose **Kernel → Restart Kernel and Run All Cells**. The command-line run writes `Reproduced.ipynb`. Both routes regenerate the plots and CSV files in `results/`. Keep a fresh copy of the ZIP to preserve the original timings.

**Expected runtime.** The reference Windows run used Python 3.12.10 and took about 30 seconds including kernel startup. Allow 1–3 minutes on a slower CPU. Installation time depends on the network. After installing the dependencies, the included sample supports offline execution. The notebook needs only a local CPU. It implements the VQC directly with Qiskit circuits and SciPy optimization.

## Reproduce the comparison

- The data seed is 42. The balanced training pool contains 400 images, with separate sets of 400 validation and 800 test images. Both models use the same training prefixes and four PCA scores scaled to [0, π].
- The first 100 training images determine the fixed PCA basis and angle ranges. Every training size contains those images. This keeps the representation constant when comparing different sample sizes.
- One experiment varies circuit blocks at 200 images. The other varies training sizes at two blocks. The shared setting appears once in the summary. Each VQC fit uses seed 7, 19 or 31, with a maximum of 180 COBYLA evaluations.
- The highest mean validation F1 selects the configuration. Its lowest training loss selects the run. The saved result used 200 training images, three blocks and seed 19. The SVM used the same 200 images, C = 1 and gamma = 0.25.
- Digit 1 is positive. Both test confusion matrices have rows [399, 1] and [0, 400] in true-label order 0, 1. The notebook verifies the batched probabilities against direct Qiskit statevectors. Floating-point differences can alter optimizer paths and timings on other systems.

## Files and evidence

| File inside `results/` | Contents |
|---|---|
| `validation_summary.csv` | Five settings, mean F1, standard deviation, fit times and SVM reference |
| `vqc_validation.csv`, `svm_validation.csv` | Per-run metrics, timing and VQC stopping conditions |
| `loss_history.csv` | Every objective evaluation for all 15 VQC runs |
| `test_predictions.csv` | Original test IDs, labels, predictions, VQC probability, SVM margin and first two PCA scores |
| `test_scores.csv` | Unrounded test metrics as proportions |
| `*.png` | Eight figures including the reference and selected circuits, confusion matrices and error example |

## Data and references

[MNIST via Keras](https://keras.io/api/datasets/mnist/) © Yann LeCun and Corinna Cortes, derived from the NIST datasets. The selected images and their visual adaptations are licensed under [Creative Commons Attribution-ShareAlike 3.0](https://creativecommons.org/licenses/by-sa/3.0/). We selected zeros and ones, reordered them into balanced samples and retained original row IDs. Pixel values in `data/mnist_01.npz` are unmodified. The reconstruction figures show projections through four principal components.

The notebook can rebuild the sample if the data file is absent. It retrieves the [Keras archive](https://storage.googleapis.com/tensorflow/tf-keras-datasets/mnist.npz), verifies the archive hash against the [Keras loader](https://github.com/keras-team/keras/blob/master/keras/src/datasets/mnist.py) and runs the sampling procedure in section 2. To test this path, copy the notebook to an empty directory and run it with network access.

The notebook and report link to the academic background and the Qiskit, SciPy and scikit-learn documentation. The formulas, circuit construction, optimization loop and comparisons are in the notebook.
