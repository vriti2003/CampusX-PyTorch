# CampusX PyTorch Notes

Hands-on Jupyter notebooks written while following the CampusX PyTorch YouTube playlist:

▶️ [PyTorch Playlist (CampusX)](https://www.youtube.com/playlist?list=PLKnIA16_Rmvboy8bmDCjwNHgTaYH2puK7)

Each notebook mirrors one video from the playlist, with the code typed out and experimented with as I went along.

## Contents

| Video | Notebook | Topic |
|-------|----------|-------|
| 2 | [Torch-tensor.ipynb](Torch-tensor.ipynb) | Tensors: creation, shapes, dtypes, math and matrix operations, reshaping, GPU, NumPy interop |
| 3 | [Torch-gradient.ipynb](Torch-gradient.ipynb) | Autograd: gradients, `requires_grad`, `backward()`, manual vs automatic differentiation |

## What's Covered

### Video 2: Tensors (`Torch-tensor.ipynb`)

- **Creating tensors**: `torch.empty`, `zeros`, `ones`, `rand`, `tensor`, `arange`, `linspace`, `eye`, `full`, and reproducibility with `torch.manual_seed`
- **Shapes**: `.shape` and the `*_like` constructors (`zeros_like`, `ones_like`, `rand_like`, `empty_like`)
- **Data types**: `.dtype`, specifying `dtype` at creation, converting with `.to()`
- **Math operations**
  - Scalar and element-wise arithmetic
  - `abs`, `neg`, `round`, `ceil`, `floor`, `clamp`
  - Reductions: `sum`, `mean`, `argmax` (with the `dim` argument)
- **Matrix operations**: `matmul`, `dot`
- **Comparison operations**: `>`, `==`
- **Special functions**: `exp`, `log`, `sigmoid`, `sqrt`
- **In-place operations**: `add_`, `relu_`
- **Copying**: reference assignment vs `.clone()`
- **GPU**: creating tensors on a CUDA device and moving them with `.to(device)`
- **Reshaping**: `reshape`, `flatten`, `permute`, `squeeze`, `unsqueeze`
- **NumPy interop**: `tensor.numpy()` and `torch.from_numpy()`

### Video 3: Autograd (`Torch-gradient.ipynb`)

- Derivatives computed by hand in plain Python, as a baseline
- Computing gradients with `requires_grad=True` and `.backward()`
- Chain rule through composed functions (e.g. `sin(x²)`)
- **Worked example**: gradients of a binary cross-entropy loss for a single-neuron (logistic regression) setup
  - Manual gradient computation with the chain rule
  - The same gradients from autograd, to confirm they match
- Gradients on vector inputs (`(x**2).mean()`)
- Clearing accumulated gradients with `x.grad.zero_()`
- Turning off gradient tracking: `requires_grad_(False)`, `detach()`, `torch.no_grad()`

## Getting Started

### Prerequisites

- Python 3.8+
- [PyTorch](https://pytorch.org/get-started/locally/)
- NumPy
- Jupyter Notebook or JupyterLab

### Installation

```bash
git clone <your-repo-url>
cd CampusX_torch

pip install torch numpy jupyter
```

### Run

```bash
jupyter notebook
```

Then open `Torch-tensor.ipynb` or `Torch-gradient.ipynb`.

> **Note:** The GPU section of `Torch-tensor.ipynb` uses `torch.device('cuda')`. It needs an NVIDIA GPU with a CUDA-enabled PyTorch build. On a CPU-only machine, skip those cells or change the device to `'cpu'`.

## Repository Structure

```
CampusX_torch/
├── README.md
├── Torch-tensor.ipynb      # Video 2: tensors
└── Torch-gradient.ipynb    # Video 3: autograd
```

## Acknowledgements

All credit for the course content goes to [CampusX](https://www.youtube.com/@campusx-official). These notebooks are my personal learning notes and are not affiliated with CampusX.
