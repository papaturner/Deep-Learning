# Deep Learning with PyTorch

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

Neural networks I built and trained in PyTorch, from a basic perceptron up to a tuned cyber attack detector.

## Results

| Project | Task | Test result |
|---|---|---|
| [Cyber Attack Detection](labs/Cyber%20Attack%20Detection%20(4.4).ipynb) | Spot network attacks | **99.3% accuracy** with zero false alarms |
| [Banknote MLP](labs/Banknote%20MLP%20(2.5).ipynb) | Spot counterfeit bills | **99.3% accuracy** and caught every counterfeit |
| [Housing Regressor](labs/Housing%20Regressor%20(3.5).ipynb) | Predict California home values | RMSE of about **$61,000** |

## Featured: Cyber Attack Detection

I compared six model configs on a validation set and only touched the test set once at the end. The final model missed 3 attacks out of 225 on 450 test samples.

<p>
<img src="docs/cyber_confusion_matrix.png" width="44%" alt="Confusion matrix">
<img src="docs/cyber_sweep.png" width="52%" alt="Train and validation loss for each config">
</p>

**What I learned:** the optimizer mattered more than anything else. SGD got 84.7% on validation while every Adam config cleared 98.8%.

## Exploring the data

Plotting home values by location draws the shape of California, with the most expensive areas along the coast.

<img src="docs/housing_map.png" width="55%" alt="California home values by location">

## What's in here

| Folder | Contents |
|---|---|
| `labs/` | My finished projects |
| `notebooks/` | Class notebooks on PyTorch, advanced models and optimization |
| `data/` | The datasets |

## Run it

```bash
git clone https://github.com/papaturner/Deep-Learning.git
cd Deep-Learning
pip install -r req.txt --extra-index-url https://download.pytorch.org/whl/cpu
jupyter notebook
```

## Author

**Maxwell Turner**, Computer Science (AI) student at Full Sail University

[LinkedIn](https://www.linkedin.com/in/maxwell-turner-081373342) | [More projects](https://github.com/papaturner)
