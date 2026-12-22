# 📡 Modulation Classifier

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Random%20Forest-orange?logo=scikitlearn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-app-red?logo=streamlit&logoColor=white)

Identifies how a radio signal is modulated (QPSK, 16QAM, FSK and others) from eight simple statistics and a Random Forest. A notebook generates the signals and trains the model, and a Streamlit app classifies signals you upload.

**Contents:** [Highlights](#-highlights) · [Architecture](#%EF%B8%8F-architecture) · [Signals](#-signals) · [Features](#-features) · [Results](#-results) · [Run it](#-run-it) · [Limitations](#%EF%B8%8F-limitations) · [Next steps](#%EF%B8%8F-next-steps)

## ✨ Highlights

- Generates 7 modulation types in NumPy: BPSK, QPSK, 8PSK, 16QAM, 64QAM, 4ASK and FSK
- Reduces each signal of thousands of samples to 8 numbers
- Compares four models: Random Forest, KNN, Logistic Regression and SVM
- **92.9% mean accuracy** in 5-fold cross-validation on 700 noise-free synthetic signals
- Streamlit app that plots an uploaded signal and predicts its type

## 🏗️ Architecture

```mermaid
flowchart TB
    subgraph TRAIN["Training: colab/train_model.ipynb"]
        direction LR
        G["Generate signals<br/>7 types × 100"] --> F1["Extract<br/>8 features"]
        F1 --> C["Drop rows with<br/>undefined features"]
        C --> SP["Split<br/>80% train, 20% test"]
        SP --> CMP["Compare<br/>4 models"]
        CMP --> GS["Tune Random Forest<br/>(grid search)"]
    end

    GS --> PKL[("best_rf_model.pkl")]

    subgraph APP["Prediction: app.py"]
        direction LR
        UP["Upload .npy"] --> CK["Check it is<br/>complex-valued"]
        CK --> PL["Plot I and Q"]
        CK --> F2["Extract the same<br/>8 features"]
        F2 --> PR["Predict"]
        PR --> OUT["Show the<br/>modulation type"]
    end

    PKL --> PR
```

Training and prediction use the same feature function, so the model sees the same kind of input in both.

### Using the app

```mermaid
sequenceDiagram
    actor U as User
    participant A as Streamlit app
    participant F as Feature extractor
    participant M as Random Forest

    U->>A: upload signal.npy
    A->>A: check the signal is complex
    A-->>U: plot of I and Q
    A->>F: signal
    F-->>A: 8 features
    A->>M: features
    M-->>A: predicted type
    A-->>U: show the prediction
```

### Project layout

```text
Modulation-Classifier-/
├── app.py                   Streamlit app
├── colab/
│   └── train_model.ipynb    signal generation, training, evaluation
├── docs/                    figures from the notebook
└── requirments.txt          Python packages
```

## 📶 Signals

A baseband signal has two parts, in-phase (I) and quadrature (Q). Each modulation type moves them in its own way:

![I and Q parts of the seven modulation types](docs/iq-signals.png)

| Type | Bits per symbol | What carries the data |
|---|---|---|
| BPSK | 1 | Phase, 2 values |
| QPSK | 2 | Phase, 4 values |
| 8PSK | 3 | Phase, 8 values |
| 16QAM | 4 | Amplitude and phase, 16 points |
| 64QAM | 6 | Amplitude and phase, 64 points |
| 4ASK | 2 | Amplitude, 4 levels |
| FSK | 1 | Frequency, 2 tones |

## 🔬 Features

The same four statistics are taken from I and from Q:

| Statistic | What it describes |
|---|---|
| Mean | Average level |
| Standard deviation | Spread |
| Skewness | Lack of symmetry |
| Kurtosis | How the values are distributed between the centre and the extremes |

Kurtosis matters most: the I and Q values together make up 56% of the tuned model's feature importance. It works because each type has its own set of amplitude levels.

## 📊 Results

**Cross-validation:** a Random Forest scored **92.86% ± 2.12%** over 5 folds, using all 700 signals and 7 types.

**Model comparison** on 100 test signals from 5 types (see [Limitations](#%EF%B8%8F-limitations)):

| Model | Test accuracy |
|---|---|
| **Random Forest** | **93–95%** over two runs |
| KNN | 84% |
| Logistic Regression | 71% |
| SVM | 69% |

**Where it makes mistakes:** the tuned model got 92 of the 100 test signals right. Most errors are 16QAM read as 64QAM, which look alike in these statistics.

<img src="docs/confusion-matrix.png" alt="Confusion matrix of the tuned Random Forest" width="440">

## 🚀 Run it

**1. Get the code**

```bash
git clone https://github.com/hackmayu/Modulation-Classifier-.git
cd Modulation-Classifier-
pip install -r requirments.txt
```

**2. Create the model.** It isn't stored in the repository. Run `colab/train_model.ipynb` in Google Colab, then put the downloaded `best_rf_model.pkl` next to `app.py`.

**3. Start the app**

```bash
streamlit run app.py
```

**4. Try it** with a QPSK signal:

```python
import numpy as np

rng = np.random.default_rng()
symbols = (rng.choice([-1, 1], 100) + 1j * rng.choice([-1, 1], 100)) / np.sqrt(2)
np.save("test_signal.npy", np.repeat(symbols, 250).astype(np.complex64))
```

## ⚠️ Limitations

- **The saved model knows 5 types.** BPSK and 4ASK have an empty Q part, so its skewness and kurtosis are undefined. The notebook drops those rows before training the model that the app uses.
- **Training signals have no noise.** The notebook includes noise and fading functions, but the training set doesn't use them. Expect lower accuracy on noisy or real radio signals.
- **All signals are synthetic.** The model hasn't been tested on recorded radio data.

## 🗺️ Next steps

- [ ] Handle the empty Q part so that the app covers all 7 types
- [ ] Train with noise and report accuracy at each signal-to-noise ratio
- [ ] Add features that use phase and frequency
- [ ] Test on recorded radio signals
