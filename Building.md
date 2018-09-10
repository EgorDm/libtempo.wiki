# Building
## Dependencies
* [libsndfile 1.0.28](http://www.mega-nerd.com/libsndfile/)
* [OpenBLAS 0.2.14](https://www.openblas.net/)
* [Armadillo 8.600.0](http://arma.sourceforge.net/)
* [FFTW 3.3.8](http://www.fftw.org/)
* [SIGPACK 1.2.4](http://sigpack.sourceforge.net/)
* [pybind11 2.2.3](https://github.com/pybind/pybind11)
* [GTEST 1.8.0](https://github.com/google/googletest)
* [Args 6.2.0](https://github.com/Taywee/args)
* [json 3.2.0](https://github.com/nlohmann/json)

## Few useful CMake flags
`DGMOCK_ROOT, Dpybind11_INCLUDE_DIR, DBLAS_LIBRARY, DLAPACK_LIBRARY, DARMADILLO_INCLUDE_DIR, DARMADILLO_LIBRARY, 
DSIGPACK_INCLUDE_DIR, DFFTW_ROOT, DPYTHON_EXECUTABLE`

## Build targets
`use cmake --build . --target my_target here`
* `main` - command line tool for tempo extraction
* `tempo_estimation_py` - python bindings for `tempo_estimation` library
* `tempo_estimation` - library with utilities for signal processign and tempo information extraction

## Build python bindings
`python pip install .`