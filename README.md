# IoT Portfolio: activity recognition from phone sensors and GPS fitness data

Group project for an IoT security module. We test how much everyday movement data reveals about a person, using machine learning and deep learning on public datasets and on our own anonymised Apple Fitness recordings.

## Contents

| Folder | What is inside |
|---|---|
| [`notebooks/`](notebooks/) | Three Jupyter notebooks. Open one and choose **Run all**: the training, results and charts appear in order |
| [`data/`](data/) | The two datasets as Excel files: the public dataset (UCI HAR) and our private Apple Fitness dataset, all runs together and one file per run |
| [`results/`](results/) | Saved metrics and every figure at 3840 x 2160, all produced by the notebooks |

## Notebooks

| Notebook | What it does | Key result |
|---|---|---|
| [`01_uci_har_motion_models.ipynb`](notebooks/01_uci_har_motion_models.ipynb) | Phone motion sensors (UCI HAR): Random Forest and two 1D CNNs recognise six everyday activities | Tested on 9 people never seen: **92.6%**, **91.6%**, **90.9%** accuracy |
| [`02_apple_fitness_data_cleaning.ipynb`](notebooks/02_apple_fitness_data_cleaning.ipynb) | Checks and cleans our Apple Fitness data, flags GPS problems, builds summaries | 99% of readings pass every check |
| [`03_gps_models_endomondo.ipynb`](notebooks/03_gps_models_endomondo.ipynb) | GPS models (Random Forest, 1D CNN, LSTM) trained on public Endomondo workouts, tested on our data with no retraining | Unseen Endomondo users 90.3% to 91.0%; our data **97.3%**, **97.8%**, **97.3%** (balanced accuracy) |

Notebooks 1 and 2 run on a normal laptop. Notebook 3 needs the 2 GB Endomondo file, so it is set up for Google Colab (or Kaggle with Internet on).

Our Apple Fitness labels were set with a speed cut-off and the GPS models also use speed, so part of the agreement on our data is expected. All results are single runs with no tuning.

## Public datasets

These links open each dataset's official page, which describes the data and links to the download.

- **UCI HAR:** [UCI Machine Learning Repository page](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones) (DOI [10.24432/C54S4K](https://doi.org/10.24432/C54S4K), licence CC BY 4.0). Notebook 1 downloads it automatically.
- **Endomondo:** [FitRec project page, UC San Diego](https://mcauleylab.ucsd.edu/public_datasets/gdrive/fitrec/FitRec-Project.html) (academic use only). Notebook 3 downloads `endomondoHR.json.gz`.

## Data files

| File | What it is |
|---|---|
| [`public_dataset_uci_har.xlsx`](data/public_dataset_uci_har.xlsx) | **Public dataset.** UCI HAR: all 10,299 windows with person, activity, train/test split and the 561 features |
| [`private_dataset_all_runs.xlsx`](data/private_dataset_all_runs.xlsx) | **Private dataset.** Our 5 Apple Fitness runs together, cleaned, with summaries, quality flags and a data dictionary |
| [`private_run_1.xlsx`](data/private_run_1.xlsx) to [`private_run_5.xlsx`](data/private_run_5.xlsx) | One file per group member's run: a summary page and every clean reading |
| [`original/apple_fitness_raw.csv`](data/original/apple_fitness_raw.csv) | The anonymised export exactly as recorded, which the notebooks read |

## Our dataset

5 runs (one per group member), 172 minutes, 19.35 km, 10,246 readings at 1 per second, labelled running or walking.

**Privacy:** no names, device IDs, real coordinates or clock times. Position is stored only as metres from each session's start point, and time only as seconds since the start.

## Setup

```
pip install numpy pandas scikit-learn torch matplotlib openpyxl jupyter
```
