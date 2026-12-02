.. _installation-page:

============
Installation
============

We assume that you have a recent python installation (python 3.8+). If this is not the case you can make one following the dedicated section on :ref:`how to get a miniforge installation<miniforge>`.

.. contents:: Table of Contents
    :depth: 3

Basic installation
==================

If you do not have a Python installation, please follow the instructions in
:ref:`this section<miniforge>` to get a Miniforge environment and install Xsuite.

Instead, if you already have a Python installation, the Xsuite packages can be
installed using pip:

.. code-block:: bash

    pip install xsuite

This installation allows using Xsuite on CPU in most scenarios. In order
to handle more complicated cases it may be necessary to install compilers with
``conda install compilers``. To use Xsuite on GPU with cupy and/or pyopencl,
you need to install the corresponding packages, as described in the
:ref:`dedicated section<gpuinst>`.

.. note::
    On most machines, when using Xsuite installed from PyPI, precompiled CPU serial
    kernels are automatically downloaded and installed with the ``xsuite`` package.
    However, it is possible to additionally prebuild multithreaded OpenMP kernels
    using ``xsuite-prebuild regenerate --kind openmp``.
    See the :ref:`relevant section<prebuiltkernels>` below for more details.


Usage in Microsoft Windows
--------------------------

Xsuite is developed and tested on Linux and macOS. However, it can also be used
on Windows.
If you are working on a Windows machine, you can install Xsuite under
Windows Subsystem for Linux using the same instructions as for a vanilla Linux
machine. To install WSL, follow the `steps outlined by Microsoft <https://learn.microsoft.com/en-us/windows/wsl/install>`_
(at the time of writing it suffices to run ``wsl --install`` in an administrator
PowerShell or CMD prompt and follow the instructions).


Update Xsuite
=============

We recommend keeping your Xsuite installation up to date. You can update it
using pip:

.. code-block:: bash

    pip install --upgrade xsuite


Developer installation
======================

If you need to develop Xsuite, you can clone the packages from GitHub and install them with pip in editable mode:

.. code-block:: bash

    git clone https://github.com/xsuite/xobjects
    git clone https://github.com/xsuite/xdeps
    git clone https://github.com/xsuite/xpart
    git clone https://github.com/xsuite/xtrack
    git clone https://github.com/xsuite/xfields
    git clone https://github.com/xsuite/xwakes
    git clone https://github.com/xsuite/xcoll

    pip install -e xobjects
    pip install -e xdeps
    pip install -e xpart
    pip install -e xtrack
    pip install -e xfields
    pip install -e xwakes
    pip install -e xcoll
    pip install xsuite --no-deps --no-binary=xsuite

This installation allows using Xsuite on CPU. To use Xsuite on GPU with cupy and/or pyopencl, you need to install the corresponding packages, as described in the :ref:`dedicated section<gpuinst>`.

The installation of Xsuite in the last line provides the prebuilt kernels. Note that, here, Xsuite is pulled from PyPI instead of being installed locally, while the kernels are being built using the local packages (as requested with the ``--no-binary`` flag). This is the correct use-case for the typical developer, as it ensures the kernels are stored in the Python environment (conda, venv, ...) instead of the local folder (which would cause difficult-to-recognise kernel conflicts if more than one environment uses this local installation). In case one wants to develop code directly related to the Xsuite prebuilt kernel mechanism (and only in that case), it makes sense to install it locally (while also making sure only a single environment uses it) with pip in editable mode:

.. code-block:: bash

    git clone https://github.com/xsuite/xsuite
    pip install -e xsuite


Testing
-------

If all of the optional dependencies have also been installed, we can
verify our installation. To install test dependencies for an Xsuite
package, one can replace the ``pip install -e some_package`` commands in
the above snippet with ``pip install -e 'some_package[tests]'``. Once
the test dependencies are also installed, we can run the tests to check
if Xsuite works correctly:

.. code:: bash

   cd ..
   PKGS=(xobjects xdeps xpart xtrack xfields)
   for PKG in ${PKGS[@]}; do
   python -m pytest xsuite/$PKG/tests
   done

.. _prebuiltkernels:

Prebuilt kernels
----------------

The ``xsuite`` package provides a set of precompiled kernels, so that commonly
used tracking scenarios can be run without the need to run the compiler on the
target machine. The precompiled kernels are distributed as binary Python wheels
on PyPI.

When the package is installed on a supported machine pip will automatically
download the appropriate kernel files and install them in the correct location,
so that Xtrack can use them. If the right versions of kernels are not installed,
Xtrack will fall back to the default behaviour of compiling the kernels on the fly.

This can happen, e.g., if the package is installed from source (e.g. by cloning
the repository or downloading the source distribution in case of an unsupported
platform). In such a case, the kernels will be compiled automatically during the
installation process when running ``pip install -e`` (see setup.py).

In order to perform tracking on CPU,
a C compiler needs to be installed on the system: when using conda, this is provided
by the ``compilers`` package (``conda install compilers``).

After the installation, you can choose to precompile some often-used kernels, in
order to reduce the waiting time spent on running the simulations later on. This
can be accomplished simply by running the following command:

.. code-block:: bash

    xsuite-prebuild regenerate
    # or, alternatively:
    xsuite-prebuild regenerate --kind serial  # default
    xsuite-prebuild regenerate --kind openmp  # (re)build only OpenMP kernels
    xsuite-prebuild regenerate --kind serial,openmp  # (re)build both CPU serial and OpenMP kernels

By default, ``xsuite-prebuild regenerate`` creates only ``serial`` kernels. Use
``--kind`` to regenerate only ``openmp`` kernels or both kinds explicitly.



Optional dependencies
=====================

MAD-X and cpymad
----------------

To import MAD-X lattices you will need the cpymad package, which can be installed as follows:

.. code-block:: bash

    pip install cpymad

PyHEADTAIL
----------

To use the PyHEADTAIL interface in Xsuite, PyHEADTAIL needs to be installed:

.. code-block:: bash

    git clone https://github.com/pycomplete/pyheadtail
    pip install cython h5py
    pip install -e pyheadtail

Other useful packages
---------------------

* ``pip install tqdm`` will enable progress bars in Xsuite in CLI and notebooks
* ``pip install cython`` to enable ``xsuite-prebuild`` functionality
* ``pip install matplotlib`` for plots
* ``pip install xplt`` is a `plotting library <https://github.com/eltos/xplt/>`_ for Xsuite and similar accelerator physics tools
* ``pip install jupyter ipympl`` to be able to create and open notebooks with interactive graphs
* ``pip install ipython`` for a better Python interactive CLI
* ``pip install pytest-xdist`` extends pytest with an ``-n N`` option that can be used to run tests on ``N`` cores
* ``pip install gitpython click gh`` needed for various Xsuite-developer related tasks


.. _gpuinst:

GPU/Multithreading support
==========================

In the following section we describe the steps to install the two supported GPU platforms, i.e. cupy and pyopencl, as
well as the multithreading library OpenMP.

Installation of cupy
--------------------

In order to use the :doc:`cupy context<contexts>`, the cupy package needs to be installed.

In Anaconda or Miniconda/Miniforge (if you don't have Anaconda or Miniconda/Miniforge, see dedicated section on :ref:`how to get a miniforge installation<miniforge>`)
this can be done as follows:

.. code-block:: bash

    conda install mamba -n base -c conda-forge
    pip install cupy-cuda12x
    mamba install -c conda-forge cuda-toolkit=12.9.0

Installation of CuPy on ROCm
----------------------------

In order to use the :doc:`cupy context<contexts>` on AMD GPUs, a ROCm build of CuPy is needed.
The recommended approach is to install ROCm from one of AMD's self-contained TheRock tarballs
and to use AMD's prebuilt CuPy wheel (``amd-cupy``). This does not require compiling CuPy from source.

The following configurations have been tested and confirmed to work as expected (Ubuntu 24.04):

.. list-table::
   :header-rows: 1

   * - GPU architecture
     - ROCm version
     - ROCm tarball
   * - ``gfx908`` (MI100)
     - 10.2.0 (stable)
     - ``https://stable.repo.amd.com/rocm/core/tarball/therock-dist-linux-gfx908-10.2.0.tar.gz``
   * - ``gfx906`` (MI50/MI60, Radeon VII)
     - 10.3.0a20261031 (nightly, experimental)
     - ``https://nightly.repo.amd.com/rocm/core/tarball/therock-dist-linux-gfx906-10.3.0a20261031.tar.gz``

Each tarball targets a single GPU architecture, so it must match your GPU. Which tarball to use
depends on whether your GPU is officially supported by ROCm:

- **Officially supported GPUs**: use the latest ROCm 10.x release for your architecture from AMD's
  official (stable) channel, ``https://stable.repo.amd.com/rocm/core/tarball/``. The tarballs follow
  the naming ``therock-dist-linux-<gfx arch>-<version>.tar.gz``. TheRock tarballs for all
  architectures are also listed at https://rocm.devreleases.amd.com/tarball-multi-arch/.
- **gfx906** (MI50/MI60, Radeon VII): this architecture is no longer part of the stable releases.
  AMD still publishes it in the nightly builds, so download the tarball from
  ``https://nightly.repo.amd.com/rocm/core/tarball/`` instead.

.. tip::

   If you prefer to use ROCm 7.x, follow the same steps but replace the ROCm 10 URLs with
   the corresponding ROCm 7 ones, i.e. a ROCm 7 tarball for your architecture and the matching
   AMD PyPI index for ``amd-cupy`` (e.g. ``https://pypi.amd.com/rocm-7.0.2/simple/``).

.. note::

   The TheRock tarball provides the ROCm user-space stack only. The ``amdgpu`` kernel driver
   must be available on the host (it ships with recent Linux kernels), and your user must be a
   member of the ``video`` and ``render`` groups to access ``/dev/kfd`` and ``/dev/dri``.

Identifying the GPU
~~~~~~~~~~~~~~~~~~~

Find the GPU architecture using (with any existing ROCm installation, or with the one installed below):

.. code-block:: bash

    rocminfo | grep Name

Example output:

.. code-block:: text

    Name:                    gfx906    <- This is the desired name
    Marketing Name:          AMD Radeon VII
    Vendor Name:             AMD
        Name:                    amdgcn-amd-amdhsa--gfx906:sramecc+:xnack-

The architecture name will be of the form ``gfx...``.

Installing ROCm from a TheRock tarball
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Install the system libraries ROCm depends on (Ubuntu/Debian):

.. code-block:: bash

    sudo apt install libnuma1 libatomic1 libquadmath0

Download the tarball for your architecture and extract it to ``/opt/rocm`` (here for ``gfx908``):

.. code-block:: bash

    GPU_ARCH=gfx908  # Replace with your GPU architecture
    ROCM_TARBALL_URL=https://stable.repo.amd.com/rocm/core/tarball/therock-dist-linux-gfx908-10.2.0.tar.gz

    sudo mkdir -p /opt/rocm
    curl -fsSL -o /tmp/rocm.tar.gz "$ROCM_TARBALL_URL"
    sudo tar -xzf /tmp/rocm.tar.gz -C /opt/rocm --no-same-owner
    rm /tmp/rocm.tar.gz

    # Check that the tarball really targets your GPU
    ls /opt/rocm/lib/rocblas/library | grep -q "$GPU_ARCH" && echo "OK" || echo "No $GPU_ARCH kernels in this tarball!"

    # Make the ROCm libraries visible to the dynamic linker
    printf '/opt/rocm/lib\n/opt/rocm/lib64\n/opt/rocm/extras/lib\n' | sudo tee /etc/ld.so.conf.d/rocm.conf
    sudo ldconfig

Then set up the environment (e.g. in your ``~/.bashrc``):

.. code-block:: bash

    export ROCM_PATH=/opt/rocm
    export ROCM_HOME=/opt/rocm
    export HIP_PATH=/opt/rocm
    export PATH="/opt/rocm/bin:/opt/rocm/extras/bin:/opt/rocm/lib/llvm/bin:$PATH"
    export LD_LIBRARY_PATH="/opt/rocm/extras/lib:/opt/rocm/lib:/opt/rocm/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}"

.. tip::

   To make ROCm available to all users of the machine, put the ``export`` lines in
   ``/etc/profile.d/rocm.sh`` instead of ``~/.bashrc``. The ``LD_LIBRARY_PATH`` line can be omitted
   there, since the ``/etc/ld.so.conf.d/rocm.conf`` file created above already makes the ROCm
   libraries visible system-wide. Users need to log in again for the change to take effect.

.. warning::

   Only one ROCm installation should be visible on the system (e.g. under ``/opt``).
   If multiple versions are present, make sure the paths above point to the intended one.

Installing AMD-CuPy
~~~~~~~~~~~~~~~~~~~

Inside your Python environment, install AMD's prebuilt CuPy wheel from AMD's PyPI index:

.. code-block:: bash

    pip install amd-cupy --extra-index-url https://pypi.amd.com/rocm-10.0.0/simple/

Check that CuPy uses the HIP backend:

.. code-block:: bash

    python -c "import cupy; print(cupy.__version__, 'HIP:', cupy.cuda.runtime.is_hip)"

.. warning::

   If your GPU is not officially supported by the installed ROCm version, ROCm and CuPy will
   often install. However, a big part of the functionality will be unavailable and will result in errors.
   For architectures other than the tested ones above, make sure the ROCm tarball and the CuPy build match.

.. note::

   Unlike the ROCm system packages, the TheRock tarball does not register its OpenCL runtime
   in ``/etc/OpenCL/vendors``. To use the same ROCm installation with the
   :doc:`pyopencl context<contexts>`, register it once and then follow the
   PyOpenCL installation section below:

   .. code-block:: bash

       sudo mkdir -p /etc/OpenCL/vendors
       find /opt/rocm -name 'libamdocl64.so*' | head -n1 | sudo tee /etc/OpenCL/vendors/amdocl64.icd

Using a container
~~~~~~~~~~~~~~~~~

A ready-made ROCm container recipe following the steps above is available in the community maintained
`xsuite-containers <https://github.com/ekatralis/xsuite-containers>`_ repository (``Dockerfile.rocm``).
It has premade recipes for ``gfx908`` and ``gfx906``; other architectures can be built by
supplying a matching ROCm tarball and CuPy build:

.. code-block:: bash

    docker build -f Dockerfile.rocm \
      --build-arg GPU_ARCH=gfx90a \
      --build-arg ROCM_TARBALL_URL=https://.../therock-dist-linux-gfx90a-<ver>.tar.gz \
      --build-arg CUPY_BUILD=amd-cupy==<ver> \
      -t xsuite:rocm-gfx90a .

To give the container access to the GPU, pass the AMD devices and groups:

.. code-block:: bash

    docker run --rm -it \
      --device=/dev/kfd --device=/dev/dri \
      --group-add $(getent group video | cut -d: -f3) --group-add $(getent group render | cut -d: -f3) \
      --security-opt seccomp=unconfined \
      xsuite:rocm-gfx90a bash

With rootless podman, use ``--group-add keep-groups`` instead of the explicit groups.

Installation of PyOpenCL
------------------------

In order to use the :doc:`pyopencl context<contexts>`, the PyOpenCL package needs to be installed.
In Anaconda or Miniconda/Miniforge this can be done as follows:

.. code-block:: bash

    conda config --add channels conda-forge  # not needed for Miniforge
    conda install pyopencl


Check that there is an OpenCL installation in the system:

.. code-block:: bash

    ls /etc/OpenCL/vendors


Make the OpenCL installation visible to pyopencl:

.. code-block:: bash

    conda install ocl-icd-system


For the PyOpenCL context we will need the `gpyfft <https://github.com/geggo/gpyfft>`_ and the `clfft <https://github.com/clMathLibraries/clFFT>`_ libraries.
For this purpose we need to install cython.

.. code-block:: bash

    pip install cython


Then we can install clfft.

.. code-block:: bash

    conda install -c conda-forge clfft


We locate the library and headers here:

.. code-block:: bash


    $ ls ~/miniforge3/pkgs/clfft-2.12.2-h83d4a3d_1/

    # gives: include  info  lib

(Or locate the directory via ``find $(dirname $(dirname $(type -P conda)))/pkgs -name "clfft*" -type d`` .)

We obtain gpyfft from github:

.. code-block:: bash

    git clone https://github.com/geggo/gpyfft

and we install gpyfft with pip providing extra flags as follows:

.. code-block:: bash

     pip install --global-option=build_ext --global-option="-I/home/giadarol/miniforge3/pkgs/clfft-2.12.2-h83d4a3d_1/include" --global-option="-L/home/giadarol/miniforge3/pkgs/clfft-2.12.2-h83d4a3d_1/lib" gpyfft/


Alternatively (if the command above does not work) we can edit the ``setup.py`` of gpyfft to provide the right paths to your clfft installation (and potentially the OpenCL directory of your platform):

.. code-block:: python

    if 'Linux' in system:
        CLFFT_DIR = os.path.expanduser('~/miniforge3/pkgs/clfft-2.12.2-h83d4a3d_1/')
        CLFFT_LIB_DIRS = [r'/usr/local/lib64']
        CLFFT_INCL_DIRS = [os.path.join(CLFFT_DIR, 'include'), ] # remove the 'src' part
        CL_INCL_DIRS = ['/opt/rocm/include']

And install gpyfft locally.

.. code-block:: bash

    pip install -e gpyfft/

Installation of OpenMP
----------------------

On Linux and on Apple Silicon Macs OpenMP support should automatically be
provided with the conda-forge ``compilers`` package. However, on Intel Macs
it may be necessary to separately install the ``llvm-openmp`` package with
``conda install llvm-openmp``. Similarly, should a manual installation on Linux
be needed, the same functionality (for GCC) is provided by the ``libgomp``
package.


.. _miniforge:

Install Miniforge
=================

If you don't have a miniconda or miniforge installation, you can quickly get one
with the following steps.




On Linux
--------

.. code-block:: bash

    cd ~
    wget https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
    bash Miniforge3-Linux-x86_64.sh
    source miniforge3/bin/activate
    pip install numpy scipy matplotlib pandas ipython pytest
    pip install jupyter ipympl # to use jupyter notebooks (optional)
    pip install cpymad # to load MAD-X lattices (optional)
    pip install xsuite

On macOS
--------

We recommend installing Xsuite inside a conda environment:

.. code-block:: bash

    cd ~
    curl -OL https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-MacOSX-$(uname -m).sh
    bash Miniforge3-MacOSX-$(uname -m).sh
    source miniforge3/bin/activate
    conda create -n xsuite_env python=3.13  # or your preferred version
    conda activate xsuite_env
    conda install compilers
    pip install numpy scipy matplotlib pandas ipython pytest
    pip install jupyter ipympl # to use jupyter notebooks (optional)
    pip install cpymad # to load MAD-X lattices (optional)
    pip install xsuite

Microsoft Windows
-----------------

If you are working on a Windows machine, you can install Miniforge under
Windows Subsystem for Linux using the same instructions as for a vanilla Linux
machine. To install WSL, follow the `steps outlined by Microsoft <https://learn.microsoft.com/en-us/windows/wsl/install>`_
(at the time of writing it suffices to run ``wsl --install`` in an administrator
PowerShell or CMD prompt and follow the instructions).
Once you have WSL installed, you can follow the Linux instructions above.

Miniforge vs Miniconda
----------------------

A miniforge installation is recommended over a miniconda installation as miniforge uses by default the "conda-forge" channel
while miniconda uses the "default" channel (https://repo.anaconda.com/pkgs/). While the "default" channel can require a paid license 
depending on its usage, the "conda-forge" channel is free for all to use (see https://docs.conda.io/projects/conda/en/latest/user-guide/concepts/channels.html).

.. note::

    The current versions of miniconda ship with the `mamba` command, which is a
    much faster reimplementation of `conda` written in C++. It can also be used.

Advanced information for developers
===================================

Building MAD-X and cpymad from source (tested with macOS)
---------------------------------------------------------

First we build ``MAD-X`` and ``cpymad`` (largely following the
recommendations found
`here <https://github.com/hibtc/cpymad/pull/114>`__ and
`here <https://hibtc.github.io/cpymad/installation/macos.html>`__):

.. code:: bash

   conda install compilers cmake

   git clone https://github.com/MethodicalAcceleratorDesign/MAD-X
   pip install --upgrade cmake cython wheel setuptools delocate
   mkdir MAD-X/build && cd MAD-X/build

   cmake .. \
       -DCMAKE_POLICY_DEFAULT_CMP0077=NEW \
       -DCMAKE_POLICY_DEFAULT_CMP0042=NEW \
       -DCMAKE_OSX_ARCHITECTURES=arm64 \
       -DCMAKE_C_COMPILER=clang \
       -DCMAKE_CXX_COMPILER=clang++ \
       -DCMAKE_Fortran_COMPILER=gfortran \
       -DBUILD_SHARED_LIBS=OFF \
       -DMADX_STATIC=OFF \
       -DCMAKE_INSTALL_PREFIX=../dist \
       -DCMAKE_BUILD_TYPE=Release \
       -DMADX_INSTALL_DOC=OFF \
       -DMADX_ONLINE=OFF \
       -DMADX_FORCE_32=OFF \
       -DMADX_X11=OFF
   # Verify in the output of the above command that libraries
   # for BLAS and LAPACK have been found. For this, you may need
   # the macOS SDK, installable with `xcode-select --install`.
   cmake --build . --target install

   cd ../..
   export MADXDIR="$(pwd)"/MAD-X/dist
   git clone https://github.com/hibtc/cpymad.git
   cd cpymad
   export CC=clang
   python setup.py build_ext -lblas -llapack
   python setup.py bdist_wheel
   delocate-wheel dist/*.whl
   pip install dist/cpymad-*.whl

   # Optionally, verify the installation of cpymad:
   pip install pandas pytest
   python -m pytest test

Rosetta installation (x86 emulation on Apple Silicon)
-----------------------------------------------------

Install miniforge as above, and then create an x86 conda environment,
like so:

.. code:: bash

   CONDA_SUBDIR=osx-64 conda create -n xsuite-x86 python=3.10
   conda activate xsuite-x86
   conda config --env --set subdir osx-64
   conda install compilers

.. note::

   You may get some warnings similar to
   ``activate_clang:69: read-only file system: /meson_cross_file.txt'``.
   These may be ignored.

After carrying out the above steps, you can install Xsuite using the
usual commands, following either the basic or a developer installation
guide, as given at the top of this page.
