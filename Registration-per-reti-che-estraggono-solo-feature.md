Vengono usati RANSAC, TEASER++ e Fast Global Registration per registrare le pointcloud a partire dalle feature estratte dalle reti.

Per usare gli algoritmi si possono salvare le feature estratte o in file .npz (modalità consigliata) o in file .csv.

## Salvataggio feature

### Salvataggio in csv

- Per ogni point cloud salvare le feature estratte in un file csv, in cui le prime tre colonne sono le coordinate del punto e le successive sono le features estratte:

```
#<comando lanciato>
x, y, z, feature1, feature2, ... , featureN
<x>, <y>, <z>, <f1>, <f2>, ... , <fN>
```

- Per ogni problema salvare in una cartella i csv delle point cloud source come `id.csv` e i csv delle point cloud target come `target.csv` dove id è l'id del problema e target è il filename della point cloud target.

[Esempio file features](https://github.com/iralabdisco/neural_registration_comparison/blob/main/results/example_features.csv)

### Salvataggio in npz

- Per ogni point cloud salvare le feature estratte in un file .npz (NON compresso):

```
np.savez("path/file.npz", xyz_down=xyz_down, features=features.detach().cpu().numpy())
```
dove xyz_down è l'array dei punti con shape (3, n) e features è l'array delle features estratte con shape (n, n_dim).

- Per ogni problema salvare in una cartella i file npz delle point cloud source come `id.npz` e i file npz delle point cloud target come `target.npz` dove id è l'id del problema e target è il filename della point cloud target.

[Esempio file features](https://github.com/iralabdisco/neural_registration_comparison/blob/main/results/example_features.npz)

## Algoritmi 

Nella cartella [registration_from_extracted_features](https://github.com/iralabdisco/neural_registration_comparison/tree/main/registration_from_extracted_features) si trovano gli script per effettuare la registration con i 3 algoritmi.

Per utilizzare i 3 script è necessario aver installato open3d e per utilizzare TEASER è necessario averlo installato.
È disponibile un'immagine docker con i requirements già installati: https://hub.docker.com/repository/docker/fdila/registration_from_features

### RANSAC

Specificare i parametri nel file ```run_ransac_benchmark_global.py``` ed eseguirlo.

Parametri in uso:

```
MAX_CORRESPONDENCE_DISTANCE = VOXEL_SIZE * 1.5
ESTIMATION_METHOD = "TransformationEstimationPointToPoint"
RANSAC_N = 3
RANSAC_CONFIDENCE = 0.999
RANSAC_MAX_ITERATION = 100000
```

### Fast Global Registration

Specificare i parametri nel file ```run_fgr_benchmark_global.py``` ed eseguirlo.

Parametri in uso:

```
DECREASE_MU = True
DIVISION_FACTOR = 1.4
ITERATION_NUMBER = 150
MAXIMUM_CORRESPONDENCE_DISTANCE = VOXEL_SIZE * 0.5
MAXIMUM_TUPLE_COUNT = 1000
TUPLE_SCALE = 0.95
TUPLE_TEST = True
USE_ABSOLUTE_SCALE = False
```

### TEASER

Specificare i parametri nel file ```run_teaser_benchmark_global.py``` ed eseguirlo.

Parametri in uso:

```
CBAR2=1
NOISE_BOUND=0.1 #voxel size
ESTIMATE_SCALING= False
ROTATION_ESTIMATION_ALGORITHM='GNC_TLS'
ROTATION_GNC_FACTOR=1.4
ROTATION_MAX_ITERATIONS=100
ROTATION_COST_THRESHOLD=1e-12
ROTATION_TIM_GRAPH='CHAIN'
INLIER_SELECTION_MODE='PMC_EXACT'
KCORE_HEURISTIC_THRESHOLD=0.5
```
