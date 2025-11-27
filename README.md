# Federated Averaging (FedAvg) audio classification

Notebook: `Copy_of_TensorFlow_Flower_1_Intro_to_FL_modified.ipynb`

## Usage (EN)
- Open in Google Colab for easiest setup.
- Run cells top-to-bottom:
  1) Install dependencies.
  2) (Optional) Mount Drive.
  3) Update `CLIENT_FOLDERS` in the config cell so each path points to a folder containing your `.npy` `features` and `labels`.
  4) Run the FedAvg training cell; adjust `ROUNDS`, `LOCAL_EPOCHS`, `BATCH_SIZE` as needed.
  5) Plot the confusion matrix to inspect results.
- Data shape assumptions: features reshape to `(16, 8, 1)`; labels are integer class ids mapped to `CLASS_LIST`.

## Utilisation (FR)
- Ouvrir le notebook dans Google Colab.
- Exécuter les cellules dans l'ordre :
  1) Installation des dépendances.
  2) (Optionnel) Montage de Google Drive.
  3) Mettre à jour `CLIENT_FOLDERS` dans la cellule de configuration pour que chaque chemin pointe vers un dossier contenant vos `.npy` `features` et `labels`.
  4) Lancer l'entraînement FedAvg ; ajuster `ROUNDS`, `LOCAL_EPOCHS`, `BATCH_SIZE` selon la durée souhaitée.
  5) Tracer la matrice de confusion pour analyser les résultats.
- Hypothèses sur les données : les features sont remodelées en `(16, 8, 1)` ; les labels sont des entiers correspondant à `CLASS_LIST`.
