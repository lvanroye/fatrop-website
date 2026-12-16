Installation
============

We recommend installing from source: you get the newest version, and a `BLASFEO <https://github.com/giaf/blasfeo>`_ built for your CPU.
BLASFEO is the only dependency.

.. code-block:: bash

   export PREFIX=/path/to/install/directory

   git clone https://github.com/giaf/blasfeo.git
   cmake -S blasfeo -B blasfeo/build -DTARGET=X64_AUTOMATIC -DCMAKE_INSTALL_PREFIX=$PREFIX
   cmake --build blasfeo/build -j4 --target install

   git clone https://github.com/meco-group/fatrop.git
   cmake -S fatrop -B fatrop/build -DBUILD_TESTS=OFF -DCMAKE_PREFIX_PATH=$PREFIX -DCMAKE_INSTALL_PREFIX=$PREFIX
   cmake --build fatrop/build -j4 --target install

``X64_AUTOMATIC`` detects an x86-64 CPU; for other CPUs, pick a `BLASFEO target <https://github.com/giaf/blasfeo?tab=readme-ov-file#supported-computer-architectures>`_.

- **Docker:** the repository contains a `Dockerfile <https://github.com/meco-group/fatrop/blob/main/Dockerfile>`_ with Fatrop and CasADi.
- **acados:** Fatrop is available in `acados <https://docs.acados.org/python_interface/index.html#native-fatrop-ocp-solver>`_ (main branch) as ``AcadosFatropOcpSolver``.
