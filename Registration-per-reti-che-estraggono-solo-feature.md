Vengono usati RANSAC, TEASER++ e Fast Global Registration per registrare le pointcloud a partire dalle feature estratte dalle reti.

Per usare gli algoritmi salvare le feature estrette nel seguente modo:

- Per ogni point cloud salvare le feature estratte in un file csv, in cui le prime tre colonne sono le coordinate del punto e le successive sono le features estratte:

```
#<comando lanciato>
x, y, z, feature1, feature2, ... , featureN
<x>, <y>, <z>, <f1>, <f2>, ... , <fN>
```

- Per ogni problema salvare in una cartella i csv delle point cloud source come `id.csv` e i csv delle point cloud target come `target.csv` dove id è l'id del problema e target è il filename della point cloud target.

[Esempio file features](https://github.com/iralabdisco/neural_registration_comparison/blob/main/results/example_features.csv)

Nella cartella [registration_from_extracted_features](https://github.com/iralabdisco/neural_registration_comparison/tree/main/registration_from_extracted_features) si trovano gli script per effettuare la registration con i 3 algoritmi.