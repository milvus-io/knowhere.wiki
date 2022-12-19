```bash
make NO_STATIC=1 NO_AFFINITY=1 USE_OPENMP=1  NO_LAPACKE=1 NO_CBLAS=1 NO_WARMUP=1 \
        NUM_THREADS=64 MAJOR_VERSION=3 LIBPREFIX=libopenblas FCOMMON_OPT="-frecursive -fopenmp"
make PREFIX=/usr/local MAJOR_VERSION=3 NUM_THREADS=64 install
rm -rf /usr/local/include/*lapacke*
```