# Human Activity Recognition from Wearable Inertial Sensors

IT8414 Deep Learning for Data Analytics, Assessment 2 (group project).

Six-class classification of human activity (walking, walking upstairs, walking
downstairs, sitting, standing, laying) from 2.56-second windows of raw
accelerometer and gyroscope signal recorded by a waist-worn smartphone
([UCI HAR dataset](DATA.md)). Two Keras (TensorFlow) models are compared, the
same library as the course labs: a 1-D CNN baseline and a CNN-LSTM. Every data split is by **subject**, so all reported
results are on people the model never trained on.

**Deployed model: the baseline 1-D CNN** (44,422 parameters). On the nine
held-out test subjects it reaches 92.2% accuracy and 0.923 macro F1 (four-seed
mean 0.913 ± 0.011). Most remaining errors are sitting ↔ standing confusions,
concentrated in people whose two postures tilt the phone almost identically
(notebook §9.4).

| Member | Notebook sections |
|---|---|
| Ahmad Abbas | 1.0–4.0 (data, EDA, split, preprocessing) and Appendix A (live demonstration) |
| Khalifa Alhashel | 5.0–7.0 (baseline, CNN-LSTM, hyperparameter experiments) |
| Rashed Ramadham | 8.0–10.0 (test evaluation, interpretability, error analysis, conclusion) |

Every code cell names its author in its first line.

## Repository layout

| Path | Contents |
|---|---|
| `IT8414_HAR.ipynb` | The notebook: all code, executed, with outputs saved |
| `IT8414_HAR.html` | HTML export of the executed notebook |
| `figures/` | Figures 1–12, written by the notebook and reused in the report |
| `scripts/get_data.py` | Downloads the dataset, verifies its SHA-256, extracts it |
| `DATA.md` | Dataset source, licence, split rationale, known limitations |
| `requirements.txt` | Pinned library versions |
| `CLAUDE.md` | Working notes and conventions used while building the project |
| `data/` | The dataset (created by `get_data.py`; not in git) |
| `models/` | Trained models, `.keras` files (created by the notebook; not in git) |

## Environment

Python **3.12.10** on Windows 10. Library versions, pinned in
`requirements.txt`:

| Library | Version |
|---|---|
| tensorflow | 2.21.0 |
| keras | 3.15.1 |
| numpy | 2.5.3 |
| pandas | 3.0.6 |
| scikit-learn | 1.9.1 |
| matplotlib | 3.11.2 |
| notebook | 7.6.3 |
| ipykernel | 7.3.0 |
| nbconvert | 7.17.1 |

Everything runs on the **CPU**. On Windows, TensorFlow 2.11 and later use the
CPU only, which is what the campus demonstration machine needs, and the models
are small enough (about 0.5 s per epoch) that a GPU brings no benefit. On Google
Colab the notebook runs unchanged with Colab's own TensorFlow.

## Setup

From the repository root, in PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python scripts/get_data.py
jupyter notebook IT8414_HAR.ipynb
```

`get_data.py` needs internet access once. After that everything runs offline.
To prepare a machine without internet access, copy the whole `data/` folder
across instead.

## Reproducing the results

Open the notebook and use **Kernel → Restart Kernel and Run All Cells**. A full
run takes about **4 minutes** on a 6-core desktop CPU (i5-12400F). Most of that
time goes to the repeated training runs in §6.3 and §7.0, which train 32 models
between them.

Every random source is seeded with `keras.utils.set_random_seed(42)` (§1.0). On
the same machine, two runs give **bit-identical** results. On a different
machine (or on Colab) results can differ in the last decimal places, because
TensorFlow may add up floating-point numbers in a different order on a
different CPU. The conclusions do not depend on those digits.

To regenerate the HTML export after a run:

```powershell
jupyter nbconvert --to html IT8414_HAR.ipynb
```

## Live demonstration

The brief allots about five minutes to the demonstration and five to the live
modification. A full run is far too slow for that on an unknown machine, so the
procedure below prepares the notebook in under a minute and leaves the slow
studies alone. Their results are already saved in the notebook's outputs.

### Before the session

1. Install the environment on the demonstration machine and check that
   `data/UCI HAR Dataset/` exists. Environment failures on the day are not
   grounds for a re-sit.
2. Rehearse the warm-up below on that machine at least once.
3. Close heavy programs such as games. A game running during one of our runs
   doubled every training time.

### Warm-up: at the start of the session

1. Open `IT8414_HAR.ipynb`.
2. In §6.3, click the markdown cell headed **"Is the difference real, or seed
   luck?"**.
3. Choose **Run → Run All Above Selected Cell**.

This runs §1.0 to §6.2. It loads the data, rebuilds the subject-wise split,
trains both models and saves them to `models/`.

| Machine | Warm-up | One baseline retrain |
|---|---|---|
| i5-12400F, 6 cores | 26 s | about 7 s |

A slower campus PC will take longer; time it there during the rehearsal.

**Do not use Run All** for the demonstration.

On **Google Colab** there is time to run everything before the session: use
**Runtime → Run all**, then keep the tab open. Every section then works live,
including §8 and §9, which need results from §6.3. The warm-up menu item there is
**Runtime → Run before** with the same cell selected.

### Demonstration: Appendix A

Scroll to **Appendix A** at the end of the notebook and run its first code cell,
which loads the saved model with `keras.models.load_model`. In the next cell,
set `split` (`"train"`, `"validation"` or `"test"`) and `index` to the window
the tutor chooses, then run it. It prints the true activity, the prediction with
its probability, and all six class probabilities, and plots the window. A
commented line in the same cell picks a window by subject and activity instead.

### Live modification: what to re-run

| Change | Edit | Then run |
|---|---|---|
| A `CONFIG` value (activation for all layers, dropout, L2, learning rate, batch size, optimiser, loss, epochs, patience, augmentation) | The `CONFIG` cell in §1.0 | The `CONFIG` cell, then **"Training the baseline"** (§5.2), then the learning-curves cell (§5.3) |
| One specific layer, e.g. the activation of `conv2` only | That layer's line in `build_baseline` (§5.1) | That cell, then §5.2 training, then §5.3 curves |
| Add or remove a layer, e.g. a second `Dropout` | `build_baseline` (§5.1), one `model.add(...)` line | Same as above. `model.summary()` in §5.1 shows the new layer table |
| The improved model | `build_cnn_lstm` in §6.1, or `CONFIG` | That cell, the §6.2 training cell, then the §6.3 curves cell |
| Anything in §8: per-class metrics, the confusion matrix on another split | The §8 cell concerned | First, once: §8's first code cell (it collects the two trained models), then the cell defining `evaluate`. Then the edited cell |

§8 uses the models in memory. After a retrain, run §8's first code cell again, or it
still shows the old model.

Two §8 calls that are one argument away from what the notebook already does:

```python
evaluate(models["Baseline CNN"], X_test_std, y_test, average=None)["recall"]   # per-class recall
plot_confusions(X_val, y_val, "validation", 8, "confusion_validation")           # validation split
```

**Restoring the original results:** set `CONFIG` back and re-run the `CONFIG`
cell, §5.2 and §6.2. Training is deterministic, so this recreates the original
models exactly on the same machine.

## Submission

The brief asks for a ZIP named `IT8414_Group[NN]_[ShortProjectTitle].zip` plus
the GitHub link. From this repository, include the notebook, its HTML export,
`figures/`, `scripts/`, `DATA.md`, `README.md` and `requirements.txt`. Leave out
`.venv/` and `data/` (`DATA.md` and `get_data.py` reproduce the dataset).

## Running on Google Colab

Open the notebook in Colab (File → Open notebook → GitHub, or File → Upload
notebook) and choose **Runtime → Run all**. The first code cell fetches this
repository and downloads the dataset if they are missing, so nothing has to be
pasted in. Do this before the session: the download needs the UCI website.

Do not `pip install -r requirements.txt` on Colab: it already has TensorFlow,
Keras and the other libraries, and reinstalling them can break the runtime.
Colab's versions and hardware differ from the pinned setup, so some numbers will
differ slightly from the saved outputs and from the text. Use the same runtime
type (CPU or T4) for rehearsal and presentation.
