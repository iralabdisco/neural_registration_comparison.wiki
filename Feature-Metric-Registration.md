Immagine docker: https://hub.docker.com/repository/docker/fdila/fmr_benchmark

Repo: https://github.com/iralabdisco/fmr_benchmark

Per eseguire i test lanciare lo script ```run_registration_global.py```.

La rete è di tipo end-to-end, quindi restituisce direttamente il risultato della registration.

## Paramteri usati

La voxel size è stata impostata a 0.1 per questioni di memoria, usando il parametro originale 0.05 non si riuscivano ad eseguire i test in quanto andava OOM.

Il numero di iterazioni è quello consigliato dagli autori del paper, ossia 10