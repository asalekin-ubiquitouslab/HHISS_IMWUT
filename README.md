# HHISS_IMWUT
Code and data for Human Heterogeneity Invariant Stress Sensing 

# **Data Availability:**  
The dataset used in this repository is publicly available in the [`data/`](./data) folder.  
Please see the detailed description below for folder structure, task definitions, and sensor information.

# HHISS Control Dataset

The **HHISS Control Dataset** contains multimodal physiological data collected from healthy participants during a controlled stress-induction study using the [Empatica E4 wristband](http://www.empatica.com/research/e4/).  

Each participant folder is named using the format:

`subject_{ID}_{hand}_{gender}`


- **ID** – anonymized numeric identifier  
- **hand** – wrist on which the device was worn (e.g., `lefthand`)  
- **gender** – participant’s self-identified gender (`male`, `female`, or `unknown`)

Each folder contains five CSV files:

acc.csv
eda.csv
ppg.csv
hr.csv
temp.csv


These files store synchronized time-series data from:
- **Accelerometer**
- **Electrodermal Activity (EDA)**
- **Photoplethysmogram (PPG)**
- **Heart Rate (HR)**
- **Skin Temperature (TEMP)**

Each CSV file includes two categorical columns:

| Column | Description |
|---------|--------------|
| `label` | The experimental task name, or `"none"` for inter-task (gap) periods. |
| `state` | The stress condition associated with the task: `"calm"`, `"stress"`, or `"none"`. |

---

## Experimental Tasks

Following prior work [[5](#references), [136](#references), [146](#references)], the protocol incorporated a sequence of tasks designed to elicit varying levels of psychophysiological arousal.

### 🩵 Non-stress (Calm) Tasks
| Task | Description |
|------|--------------|
| **`jelly`** | Watching a calming video of jellyfish floating in the ocean with relaxing music. |
| **`count`** | Performing a simple counting task from 0 to 60. |
| **`good`** | Recalling and describing a recent positive personal memory. |
| **`animal`** | Watching a nature video clip from *National Geographic*. |

### 🔴 Stress-inducing Tasks
| Task | Description |
|------|--------------|
| **`prepareSong`** | Preparing to sing a song within 30 seconds (anticipatory stress). |
| **`stroop`** | Performing a color–word Stroop test. |
| **`stress`** | Watching a stress-eliciting video clip containing scenes from *The Shining* and haunted-house footage. |
| **`arithmetic`** | Performing serial subtraction, counting backward from 1000 by 17. |
| **`bad`** | Recalling and describing a recent negative personal experience. |

This structured design enables the study of multimodal physiological responses across calm and stress conditions, supports the development of domain-generalizable stress detection models, and provides an interpretable benchmark for cross-participant affective modeling.

---

## II.2  Data from Empatica E4

Physiological data were collected using the [Empatica E4](http://www.empatica.com/research/e4/) wristband, worn on each subject’s non-dominant wrist.  
Sampling rates varied across sensors as summarized below.  
| File | Sampling Rate | Description |
|------|----------------|-------------|
| **`ACC.csv`** | 32 Hz | Contains three columns (`acc0`, `acc1`, `acc2`) corresponding to the accelerometer’s X, Y, and Z axes. Data are provided in units of 1/64 g. |
| **`BVP.csv`** | 64 Hz | Raw photoplethysmogram (PPG) signal. |
| **`EDA.csv`** | 4 Hz | Electrodermal activity (EDA) in μS. |
| **`TEMP.csv`** | 4 Hz | Skin temperature in °C. |

## 📄 Citation

If you find this dataset useful, please cite the following papers:

> **Yi Xiao, Harshit Sharma, Sawinder Kaur, Dessa Bergen-Cico, and Asif Salekin. 2025.**  
> *Human Heterogeneity Invariant Stress Sensing.*  
> *Proc. ACM Interact. Mob. Wearable Ubiquitous Technol.* 9 (3), Article 142 (September 2025), 42 pages.  
> [https://doi.org/10.1145/3749465](https://doi.org/10.1145/3749465)

> **Yi Xiao, Harshit Sharma, Zhongyang Zhang, Dessa Bergen-Cico, Tauhidur Rahman, and Asif Salekin. 2023.**  
> “Reading Between the Heat”: Co-Teaching Body Thermal Signatures for Non-intrusive Stress Detection.  
> *Proc. ACM Interact. Mob. Wearable Ubiquitous Technol.* 7 (4), Article 189 (December 2023), 30 pages.  
> [https://doi.org/10.1145/3631441](https://doi.org/10.1145/3631441)


## Source code
- `losses.py` defines the loss functions for the HHISS model, as well as for IRM, Vrex, DRO, and others.  
- `main.py` contains the code to train the HHISS model.  
- `models.py` defines the PyTorch model used for training.  
- `myutils.py` contains utility functions for change score normalization.  
- `overparameterized.py` includes the code to train the overparameterized IRM model.  
- `preprocess.py` includes the code to extract features from raw signals.  
- `prune_utils.py` provides utility functions for subject-wise pruning.  
- The `stats_analysis` folder contains the Jupyter Notebook `lmm_oud.ipynb`, which analyzes extracted features using a Linear Mixed Effects Model (LMM) to perform pairwise comparisons between datasets and identify significant features that differentiate between stress and calm tasks.  
- The `ckpt` folder holds the checkpoints.
  
## How to Run
To extract the features from raw signals
```commandline
python preprocess.py
```

To train the overparameterized IRM model
```commandline
python overparameterized.py
```

To train the HHISS model
```commandline
python main.py
```
