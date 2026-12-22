# Biologically Inspired Computing: link prediction with GNNs

**Author:** Dragana Trifunova (index 223044), FINKI, Skopje, Republic of North Macedonia

This project uses biologically inspired algorithms (GP, ACO, AIS, PSO, GA, ABC, local search and SOM) to find better Graph Neural Networks for link prediction on the `ogbl-ppa` dataset. The full documentation is in `Dokumentacija-finalna.pdf`.

## Notebooks

* `Biologically_inspired_computing_basis_223044.ipynb` is the basic notebook. It is only stored here and is **not used** to get the results: it was split into the two notebooks below.
* `Biologically_inspired_computing_GP_ACO_AIS_223044.ipynb` (run first) prepares the data, trains the baseline models and searches for architectures with GP, ACO and AIS.
* `Biologically_inspired_computing_PSO_GA_LOCAL_ABC_223044 (1).ipynb` (run second) tunes the hyperparameters with PSO, GA, ABC and local search, then does the analysis (including SOM), the final test and the visualizations.

## Saved results (`tetratka` means notebook)

* `tetratka1.pkl`: results of the first notebook (the best architectures found by GP, ACO and AIS, and the baseline results).
* `tetratka2_fin.pkl`: results of the tuning in the second notebook (architecture, hyperparameters and score after each optimizer for every model).
* `tetratka2_hps.pkl`: hyperparameters and AUC after each optimizer, recovered from the tuning log.
* `tetratka2_final.pkl`: final results of the second notebook.
