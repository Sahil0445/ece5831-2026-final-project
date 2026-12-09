# Early Warning of Bus Voltage Collapse in an EV Charging DC Microgrid

**ECE 5831 Pattern Recognition and Neural Networks, Fall 2026, final project**
University of Michigan-Dearborn

**Team:** Apoorv Mohan Satpute, Atharva Gujarathi, Sahil Pravin Manikshete

## Summary
Fast EV chargers can overload a bus of a DC microgrid and make its voltage collapse within seconds.
We built a pooled pattern recognition detector that predicts, for every charging bus and every second, whether the bus will collapse within the next 10 s, and sheds that bus to 30% of its charging demand when it warns.
We compared eight classifiers on a simulated 10-bus, 800 V microgrid and tested the best ones in closed loop on unseen data: a tuned 770 V undervoltage alarm prevented all 137 test collapses, and a learned detector pair prevented 134 with about 20% fewer false alarms.

## Links
| Item | Link |
|---|---|
| Presentation slides | [slides](https://drive.google.com/drive/folders/1lTVEJmLN4jk2aq0lOG0EpEuE_cLuxkRL?usp=sharing) |
| Final report | [report](https://drive.google.com/drive/folders/1pJS3fi_f0fr5DqVdsHi1fb6s15QNPqG2?usp=sharing) |
| Dataset | [dataset](https://drive.google.com/drive/folders/1a8oGb1t5lA3hOmOlRPbaOJhmu4JbqLV8?usp=sharing) |

## What is in this repository
| File | Content |
|---|---|
| `final-project.ipynb` | Main notebook (executed): data, features, 5-fold cross-validation of the classifiers, closed-loop results, example run C011 |
| `requirements.txt` | Python packages |
| `data/` | Not stored on GitHub because of its size. Download it from the dataset link and put it next to the notebook |

## Dataset (`data/` folder)
| File | Content |
|---|---|
| `bus_rows_B.parquet` | Development set B: 40 simulated runs, one row per charging bus per second, 138 features plus 68 trend features, time to collapse, fold number |
| `feature_sets.json` | Column names of the strict (100) and full (138) feature sets and their trend features |
| `offline_results_all_models.csv` | Out-of-fold AP and AUC of all eight models, both feature sets |
| `closed_loop/*.csv` | Per-bus closed-loop results of every system on test sets C, D and E |
| `C011_no_shedding.csv`, `C011_warnings.csv`, `C011_closed_loop.png` | Example unseen run C011 |

## How to run
1. Install Python 3.10 or newer, then: `pip install -r requirements.txt`
2. Download the `data/` folder from the dataset link and place it next to `final-project.ipynb`.
3. Start Jupyter (`jupyter notebook`), open `final-project.ipynb` and choose **Run All**.
   It takes about 5 to 15 minutes on a laptop. For a quick run, remove `"MLP"` and `"MLP+T"` from `MODELS` in the first code cell.

The microgrid simulations were run in MATLAB/Simulink R2024b; the notebook uses their saved outputs.

## Main results
| | Result |
|---|---|
| Best offline model | Ensemble of MLP and gradient boosting with trend features, average precision 0.66 (random: 0.0011) |
| Set C, closed loop | MLP+T (rule 1) left 10 of 55 collapses; the MLP pair and the 770 V alarm left 0 |
| Sets C, D, E (unseen) | 770 V alarm: 137 of 137 prevented, 81 false alarms; learned systems: 134 of 137, 65 false alarms |
