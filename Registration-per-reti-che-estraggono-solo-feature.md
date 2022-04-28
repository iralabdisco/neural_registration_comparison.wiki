Vengono usati RANSAC, TEASER++ e Fast Global Registration per registrare le pointcloud a partire dalle feature estratte dalle reti.

Per usare gli algoritmi si possono salvare le feature estratte o in file .npz o in file .csv (da convertire successivamente in .npz con l'utility csv2npz prensente nella repo).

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

- Per ogni point cloud salvare le feature estratte in un file .npz:

```
np.savez_compressed("path/file.npz", xyz_down=xyz_down, features=features.detach().cpu().numpy())
```
dove xyz_down è l'array dei punti con shape (n, 3) e features è l'array delle features estratte con shape (n, n_dim).

- Per ogni problema salvare in una cartella i file npz delle point cloud source come `id.npz` e i file npz delle point cloud target come `target.npz` dove id è l'id del problema e target è il filename della point cloud target.

[Esempio file features](https://github.com/iralabdisco/neural_registration_comparison/blob/main/results/example_features.npz)

## Algoritmi 

Nella cartella [registration_from_extracted_features](https://github.com/iralabdisco/neural_registration_comparison/tree/main/registration_from_extracted_features) si trova lo per effettuare la registration con i RANSAC, Fast Global Registration o TEASER.

Per utilizzare lo script è necessario aver installato open3d e per utilizzare TEASER è necessario averlo installato.
È disponibile un'immagine docker con i requirements già installati: https://hub.docker.com/repository/docker/fdila/registration_from_features

Nel file ```run_registration_global.py``` specificare:

- L'algoritmo da utilizzare
- Il file di configurazione contentente i parametri dell'algoritmo
- La metrica di distanza da usare per trovare le corrispondenze
- Il flag che indica se effettuare il filtro mutuale per le corrispondenze (ovvero se verificare che la corrispondeza source -> target sia anche la corrispondenza target -> source)

Per ogni algoritmo è presente un file di configurazione json con i vari parametri.

Nota sui parametri:

- Per RANSAC settare "max_correspondence_distance" a VOXEL_SIZE * 1.5
- Per Fast Global Registration settare "maximum_correspondence_distance" a VOXEL_SIZE*0.5
- Per TEASER settare "noise_bound" a VOXEL_SIZE
