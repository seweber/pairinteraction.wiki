# Installation for GNU/Linux

By installing a [pairinteraction software package for GNU/Linux](https://github.com/seweber/pairinteraction/releases), the pairinteraction Python 3 library gets installed as well. Everything should work out-of-the-box.

# Installation for Windows

1. If not already done, download the [Windows version of the the pairinteraction software](https://github.com/seweber/pairinteraction/releases) and install it. For the following, we assume that it is installed to the location "C:\Program Files\pairinteraction".

2. We recommend to use the Python 3 distribution [Miniconda](https://conda.io/miniconda.html) or [Anaconda](https://www.anaconda.com/distribution/). Then, the pairinteraction Python 3 library and its dependencies are installed by executing the following commands in the Anaconda command prompt:
        
        conda install numpy scipy pyzmq conda-build

        conda develop "C:\Program Files\pairinteraction"

    Alternatively, without Miniconda or Anaconda, you can install the dependencies "numpy", "scipy", and "pyzmq" manually and copy or link the folder "C:\Program Files\pairinteraction\libpairinteraction" to the Python package search path.

# Installation for OS X

1. If not already done, download the [OS X version of the the pairinteraction software](https://github.com/seweber/pairinteraction/releases) and install it. For the following, we assume that it is installed to the location "/Applications/pairinteraction.app".

2. We recommend to use the Python 3 distribution [Miniconda](https://conda.io/miniconda.html) or [Anaconda](https://www.anaconda.com/distribution/). Then, the pairinteraction Python 3 library and its dependencies are installed by executing the following commands in the terminal:
        
        conda install numpy scipy pyzmq conda-build

        conda develop "/Applications/pairinteraction.app/Contents/Resources"

        install_name_tool -add_rpath $CONDA_PREFIX/lib "/Applications/pairinteraction.app/Contents/Resources/libpairinteraction/_picomplex.so"

        install_name_tool -add_rpath $CONDA_PREFIX/lib "/Applications/pairinteraction.app/Contents/Resources/libpairinteraction/_pireal.so"

   Alternatively, without Miniconda or Anaconda, you can install the dependencies "numpy", "scipy", and "pyzmq" manually and copy or link the folder "/Applications/pairinteraction.app/Contents/Resources/libpairinteraction" to the Python package search path. You have to use "install_name_tool" accordingly.
