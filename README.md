# MNIST with Neural Networks (NN)

**Exploring Neural Networks for reconstruction and denoising of hand‑written digit images in MNIST.**  
This project contains experiments and notebooks applying neural network models to the MNIST dataset, including tasks such as reconstruction and denoising.

---

## Table of Contents

- [Motivation](#motivation)  
- [Features](#features)  
- [Repository Structure](#repository-structure)  
- [Installation & Requirements](#installation--requirements)  
- [Usage](#usage)  
- [Experiments](#experiments)  
- [Results & Evaluation](#results--evaluation)  
- [Future Work](#future-work)  
- [Contributing](#contributing)  
- [License](#license)  

---

## Motivation

The MNIST dataset is a classic benchmark in machine learning and neural networks. This project aims to explore how neural networks can:

- Reconstruct image inputs (autoencoder-style)  
- Remove noise (denoising autoencoders)  
- Compare different architectures or hyperparameters on these tasks  

These tasks not only help understand neural network fundamentals but also have practical relevance (e.g. signal/noise separation, feature learning, compression).

---

## Features

- Implementation of neural network models for image reconstruction  
- Denoising experiments (adding noise and training networks to recover clean images)  
- Analysis and comparison of performance metrics  
- Jupyter notebook(s) with explanations, visualizations, and code  

---

## Repository Structure

```
├── LICENSE
├── README.md
├── TP_NN_ALEJOS‑RODRIGUEZ.ipynb
└── (other scripts, data, or modules if present)
```

- `TP_NN_ALEJOS‑RODRIGUEZ.ipynb` — main notebook with experiments, code cells, plots, and commentary  
- `LICENSE` — MIT license file  
- (You may have additional .py modules or data folders that could be added here)  

---

## Installation & Requirements

To run the notebook and experiments, you’ll need:

- Python 3.x  
- Key libraries such as:  
  - `numpy`  
  - `matplotlib`  
  - `tensorflow` or `keras` / `pytorch` (whichever you used)  
  - `scikit-learn`  
  - `jupyter`  

You can install them using `pip` (or `conda`). For example:

```bash
pip install numpy matplotlib tensorflow scikit-learn jupyter
```

You can also use the `requirements.txt` file, you can do:

```bash
pip install -r requirements.txt
```

---

## Usage

1. Clone this repository:

   ```bash
   git clone https://github.com/fredo123aaa/MNIST-with-Neural-Networks-NN-.git
   cd MNIST-with-Neural-Networks-NN-
   ```

2. Launch the Jupyter notebook:

   ```bash
   jupyter notebook TP_NN_ALEJOS‑RODRIGUEZ.ipynb
   ```

3. Follow through the notebook. It typically contains:

   - Loading and preprocessing MNIST dataset  
   - Adding noise (for denoising tasks)  
   - Defining neural network architectures  
   - Training, validation, and testing  
   - Visualizing results (original, noisy, reconstructed)  
   - Evaluating performance (e.g. MSE, accuracy, visual inspection)  

4. You can modify architectures, hyperparameters (learning rate, number of layers, activation functions), or noise levels to experiment.

---

## Experiments

Within the notebook, you might find (or can add):

- **Autoencoder** — compress and reconstruct MNIST images  
- **Denoising Autoencoder** — train on noisy images to reconstruct clean ones  
- Comparisons of different network depths or latent sizes  
- Effects of noise type or noise intensity  
- Visual comparison: original vs noisy vs reconstructed  
- Quantitative metrics (e.g. Mean Squared Error)  

---

## Results & Evaluation

You should include in the notebook:

- Plots of sample reconstructions and denoising results  
- Metric tables comparing models or settings  
- Discussion: what works, what doesn’t, trade‑offs, failure cases  
- Observations (e.g. overfitting, underfitting, how latent dimension affects output quality)

---

## Future Work

Some ideas to extend this repo in the future:

- Try convolutional autoencoders (CNN-based)  
- Experiment on more challenging datasets (e.g. CIFAR, Fashion-MNIST)  
- Add regularization (dropout, weight decay)  
- Implement variational autoencoders (VAE)  
- Compare against more advanced denoising methods (e.g. Denoising Diffusion, GAN-based denoising)  
- Hyperparameter search (grid search or Bayesian optimization)  

---

## Contributing

Contributions, suggestions, or issue reports are welcome!  
If you’d like to contribute:

1. Fork the repository  
2. Create a new branch (`git checkout -b feature/YourFeature`)  
3. Make your changes  
4. Commit and push  
5. Open a Pull Request with a description of what you’ve done  

Please ensure your code is clean, documented, and that your notebook runs end-to-end.

---

## License

This project is licensed under the **MIT License**.  
See the [LICENSE](LICENSE) file for details.
