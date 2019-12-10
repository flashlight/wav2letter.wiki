### 1. flashlight

`wav2letter++` uses **[flashlight](https://github.com/facebookresearch/flashlight/)** as its core ML backend.
- Please follow the provided [install procedures](https://fl.readthedocs.io/en/latest/installation.html).
- wav2letter++ requires flashlight built with distributed training enabled (default).

### 2. KenLM

`wav2letter++` uses [KenLM](https://github.com/kpu/kenlm) to allow beam-search decoding with an n-gram language model.
- _At least one_ of LZMA, BZip2, or Z is required for LM compression with KenLM.
- It is highly recommended to build KenLM with position-independent code (`-fPIC`) enabled, to enable python compatibility.
- After installing, run `export KENLM_ROOT_DIR=...` so that `wav2letter++` can find it. This is needed because KenLM doesn't support a `make install` step.

Example build commands on Ubuntu:

    sudo apt-get install liblzma-dev libbz2-dev libzstd-dev
    git clone https://github.com/kpu/kenlm.git
    cd kenlm
    mkdir -p build && cd build
    cmake .. -DCMAKE_BUILD_TYPE=Release -DKENLM_MAX_ORDER=20 -DCMAKE_POSITION_INDEPENDENT_CODE=ON
    make -j16
    # don't forget to export KENLM_ROOT_DIR

### 3. Additional Dependencies

The following additional packages are required:
- Any CBLAS library, i.e. _at least one_ of these:
	- [ATLAS](http://math-atlas.sourceforge.net/)
	- [OpenBLAS](https://www.openblas.net/)
	- [Accelerate](https://developer.apple.com/documentation/accelerate/blas)
	- [Intel MKL](https://software.intel.com/en-us/mkl) (used preferentially if present)
- [FFTW3](http://www.fftw.org/)
- [libsndfile](https://github.com/erikd/libsndfile)
	- Should be built with `Ogg`, `Vorbis`, and `FLAC` libraries.
- [gflags](https://github.com/gflags/gflags)
- [glog](https://github.com/google/glog)

Example (Ubuntu). The following command will install all the above packages:

    apt-get install libsndfile1-dev libopenblas-dev libfftw3-dev libgflags-dev libgoogle-glog-dev

### 4. Optional Notes

The following dependencies should be already installed for flashlight:
- A C++ compiler with good C++11 support (e.g. g++ >= 4.8)
- [cmake](https://cmake.org/) >= 3.5.1, and `make`
- [CUDA](https://developer.nvidia.com/cuda-downloads) >= 9.2, only if using CUDA backend

The following dependencies are automatically downloaded and built by cmake:
- [gtest and gmock](https://github.com/google/googletest) 1.8.1, only if building tests
- [CUB](https://github.com/NVlabs/cub) 1.8.0, only if using CUDA backend

The following dependencies are optional:
- [OpenMP](https://www.openmp.org/), if present, will be used for better performance.
