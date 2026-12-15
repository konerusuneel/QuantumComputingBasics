# Quantum Computing Basics

A collection of Jupyter notebooks covering basic quantum computing concepts with Python and Qiskit. The notebooks demonstrate quantum states, matrix operations, operators, measurement, histograms, and Bloch sphere visualization.

## Contents

The repository includes 24 notebooks organized into the following topics:

| Topic | Notebooks |
| --- | --- |
| Environment and state basics | `01_environment_info.ipynb`, `02_ket_sum.ipynb`, `11_state_validity.ipynb` |
| Matrix operations | `03_matrix_sum.ipynb`, `04_matrix_products.ipynb` |
| LaTeX and vector visualization | `05_latex_m1_ket1.ipynb` through `12_v_latex.ipynb` |
| Measurement and histogram examples | `13_measure_v.ipynb`, `14_v_histogram.ipynb` |
| Quantum operators | `15_operator_y.ipynb`, `16_operator_h.ipynb`, `17_operator_s.ipynb`, `18_operator_t.ipynb` |
| Bloch sphere examples | `20_bloch_t.ipynb`, `21_bloch_h.ipynb`, `22_bloch_y.ipynb`, `23_bloch_s.ipynb`, `24_bloch_z.ipynb` |

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- Qiskit and the required visualization dependencies used by the notebooks

A Conda environment named `qiskit-env` is used as an example below.

## Setup

Create and activate a Conda environment:

```bash
conda create --name qiskit-env python=3
conda activate qiskit-env
```

Install Jupyter and register the environment as a notebook kernel:

```bash
python -m pip install jupyter ipykernel
python -m pip install qiskit qiskit-aer matplotlib pylatexenc
python -m ipykernel install --user --name qiskit-env --display-name "Python (qiskit-env)"
```

## Running the notebooks

Start Jupyter Notebook from the repository directory:

```bash
jupyter notebook
```

Then open any notebook and select **Python (qiskit-env)** from the kernel menu.

To use JupyterLab instead:

```bash
jupyter lab
```

## Updating notebook kernels

If a notebook is assigned to an old or missing kernel, open it in Jupyter and choose:

**Kernel > Change Kernel > Python (qiskit-env)**

Alternatively, update the kernel metadata for every notebook in the repository with this shell script:

```bash
for file in *.ipynb
do
  jq '
    .metadata.kernelspec = {
      "name": "qiskit-env",
      "display_name": "Python (qiskit-env)",
      "language": "python"
    }
  ' "$file" > "tmp_$file" && mv "tmp_$file" "$file"
done
```

Verify that the required `jq` command is installed before running the script:

```bash
jq --version
```

Alternatively, list the available kernels from the terminal:

```bash
jupyter kernelspec list
```

## Contributing

Edits and improvements are welcome. Before submitting a change:

1. Run each modified notebook from start to finish.
2. Clear output and temporary checkpoint files if they are not needed.
3. Verify that the notebook metadata and code execute correctly.

## License

Add your preferred license for the repository here.

