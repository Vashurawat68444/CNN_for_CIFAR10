# CNN for CIFAR-10

This project implements a convolutional neural network (CNN) in PyTorch to classify images from the CIFAR-10 dataset.

The CIFAR-10 dataset contains 60,000 32x32 color images across 10 classes:

- airplane
- automobile
- bird
- cat
- deer
- dog
- frog
- horse
- ship
- truck

## Dataset

The dataset file is **not included in this repository**. When the notebook runs, `torchvision` automatically downloads the CIFAR-10 training and test data into the `data/` directory.

## Model

The network uses three convolutional blocks followed by two fully connected layers:

- 3 convolutional layers with 32, 64, and 128 filters
- ReLU activation after each convolution
- Max pooling after each convolutional block
- Fully connected hidden layer with 256 units
- Output layer with 10 classes

The notebook trains the model for 10 epochs using cross-entropy loss and the Adam optimizer.

## Requirements

- Python 3
- PyTorch
- torchvision
- Jupyter Notebook or JupyterLab

Install the Python dependencies with:

```bash
pip install torch torchvision jupyter
```

## Run the Notebook

1. Clone the repository:

   ```bash
   git clone https://github.com/Vashurawat68444/CNN_for_CIFAR10.git
   cd CNN_for_CIFAR10
   ```

2. Install the dependencies:

   ```bash
   pip install torch torchvision jupyter
   ```

3. Start Jupyter:

   ```bash
   jupyter notebook
   ```

4. Open `CNN_for_CIFAR10.ipynb` and run all cells.

The data will be downloaded automatically on the first run, and the notebook will train the model and report test accuracy.
