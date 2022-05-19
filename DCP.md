Codice per DCP: https://github.com/iralabdisco/dcp_benchmark

Immagine Docker: https://hub.docker.com/repository/docker/fdila/dcp_benchmark

La rete è stata scartata per il troppo utilizzo di memoria.

La dimensione massima delle due point cloud che riusciamo a gestire con una GPU GeForce GTX 1080 Ti con 11GB di memoria è di 5350 punti ciascuna.
Le point cloud sono salvate come tensori pytorch con elementi float32, la dimensione massima in byte è quindi di 64200 byte per point cloud.