Repository DCP: https://github.com/iralabdisco/dcp_benchmark

Docker image: https://hub.docker.com/repository/docker/fdila/dcp_benchmark

This network was discarded because it required too much GPU memory.
The maximum dimension of the point clouds that we can handle using a GTX1080 Ti GPU with 11GB of memory is 5350 points.
The point clouds are saved as pytorch tensors wiht float32 elements, the maximum dimension in bytes is 64200 bytes per point cloud