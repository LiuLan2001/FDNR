# FDNR
This repository contains the official implementation of the following Pacific Graphics 2026 paper:

**A Frequency-Decomposed Residual Learning Framework for Volume Data Neural Representation**

📄 Paper: https://onlinelibrary.wiley.com/doi/abs/10.1111/cgf.70618

## Repository Structure

```text
FDNR/
├── OURS.py
├── utils.py
├── OURS_base/
│   ├── load_data.py
│   ├── model.py
│   └── train.py
└── dataset/
```

## Code Description

### `utils.py`

`utils.py` contains utility functions used by our method, such as dataset selection, learning rate scheduling, and other training utilities.

### `OURS_base/`

`OURS_base/` contains the implementation of our proposed method.

- `load_data.py`: data loading and preprocessing for our method.
- `model.py`: model definition of our frequency decomposition INR framework.
- `train.py`: data loading, training, inference, and output generation for our method.

### `OURS.py`

`OURS.py` is the main script for training and inference of our proposed method.

Example usage:

```bash
python OURS.py --dataset vortex --mode train
```

For evaluation or inference only:

```bash
python OURS.py --dataset vortex --mode eval
```


## Training Recommendations

> [!IMPORTANT]
> For large-scale data compression (e.g., datasets exceeding 10 GB), the increased number of parameter updates per epoch may lead to unstable training at higher learning rates. Therefore, we recommend reducing the learning rate from `5e-5` to `2e-5` to improve training stability.


## Dataset

The `dataset/` folder contains example volume data used by the scripts. The raw volume files are read during training and inference according to the dataset name specified by the command line arguments.

## Outputs

The training and inference outputs are saved under the result directory specified in the scripts. Please check the corresponding output folders after running training or inference.

## Environment

The experiments were conducted on a Linux workstation with an NVIDIA GeForce RTX 4090 GPU.

Main environment:

- Python 3.8.19
- PyTorch 2.1.2 + CUDA 12.1
- NVIDIA Driver 550.100
- GPU: NVIDIA GeForce RTX 4090, 24 GB memory
- NumPy 1.24.4
- SciPy 1.10.1
- scikit-image 0.21.0
- Matplotlib 3.7.5
- tqdm 4.66.4

The code may also run under other compatible CUDA/PyTorch environments.
