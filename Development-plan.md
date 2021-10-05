# Development plan

## SPECFEM3D_Cartesian
last update: March, 2021


| Feature | Priority | Timeline | Status | Version |
----------|----------|----------|------|-----|
| GPU rate&state friction | medium | 2021-03 | [100%] :heavy_check_mark: | version 3.0 |
| waterlayered_halfspace/ misses GPU output for acoustic domains | medium | - | :cloud_with_rain: | version 3.0 |
| HIP version | medium | Q1 2021 | [50%] :wrench: | version 3.0 |
| local time stepping     | medium | Q2 2021 | [25%] :cloud_with_rain: :thumbsup: |
| add inversion example | medium | - | :cloud_with_rain: |
| poroelastic attenuation | medium | - | :cloud_with_rain: |
| incorporate utils/CPML meshing | low | - | :zzz: |
| power law attenuation | low | - | - |
| PML on GPU | low | - | - |
| undo_att & PML for kernels | low | - | - |
| simplify split-node meshing for surfaces | low | - | - |
| higher-order time scheme symplectic | low | - | - |
| OpenCL version | low | - | - |
| PHDF5 & IO server support<p><br>from [Masaro's modified version](https://github.com/mnagaso/specfem3d/tree/phdf5_support_plus_io_server)<p> | medium | - | - |

***

| Issue | Priority | Timeline | Status |
----------|----------|----------|------|
| GPU fix tpv5/ example   | medium | 2021-03 | [100%] :heavy_check_mark: |
| GPU check homogeneous_halfspace_HEX8_elastic_no_absorbing/    | medium | - | [10%] :wrench: |
| GPU check homogeneous_halfspace_HEX27_elastic_no_absorbing/   | medium | - | [10%] :wrench: |
| GPU check small_example_coupling_FK_specfem/ | medium | - | [10%] :wrench: |

***

## Continuous testing

[**Github Actions**](https://github.com/geodynamics/specfem3d/actions)<br>
![Workflow](https://github.com/geodynamics/specfem3d/actions/workflows/CI.yml/badge.svg)
<br>
OS: Linux (Ubuntu-latest 20.04, Ubuntu 16.04), MacOS (v10.15 Catalina)<br>
- for Pull requests:
  note, not working on geodynamics devel branch yet (not sure why...); only in personal repo danielpeter/specfem3d/
  - make
  - make tests

[**Buildbot**](http://specfem3d-buildbot.princeton.edu/waterfall)<br>
OS: Linux (Springdale Linux release 6.10)<br>
compiler: GCC, Intel (v13.0), CUDA (v5.5)

- for Pull requests:
  - make  
  - make --with-mpi  
  - make --without-mpi
  - make --with-openmp  
  - make --enable-double-precision
  - make --with-cuda=cuda5  
  - make (w/ Intel)
  - make tests

- nightly builds:
  - homogeneous_halfspace_HEX8_elastic_no_absorbing
  - homogeneous_halfspace_HEX8_elastic_absorbing_Stacey_5sides



[**Travis-CI**](https://travis-ci.org/github/geodynamics/specfem3d)<br>
[![Build Status](https://travis-ci.org/geodynamics/specfem3d.svg?branch=devel)](https://travis-ci.org/geodynamics/specfem3d)
<br>
- for Pull requests:
  - 35 different tests compile and run a limited number of timesteps
  - tests serial & MPI version
  - tests single & double precision
  - tests NGLL 5 & NGLL 6
  - tests Hex8 & Hex27 (NGNOD)
  - tests CMTSOLUTION & FORCESOLUTION source
  - tests Newmark & LDDRK time scheme
  - tests OpenMP version
  - tests acoustic, elastic & poroelastic media
  - tests SoCal w/ 1D_SoCal, 1D_PREM, 1D_Cascadia

[**Code coverage**](https://app.codecov.io/gh/geodynamics/specfem3d)<br>
[![codecov](https://codecov.io/gh/geodynamics/specfem3d/branch/devel/graph/badge.svg)](https://codecov.io/gh/geodynamics/specfem3d)
<br>
  - integrated through travis tests
  - includes only CPU code tests

**Jenkins**<br>
OS: Linux (Ubuntu 16.04.7 LTS)<br>
compiler: GCC (v5.4.0), CUDA (v10.1)<br>
hardware: CPU Intel(R) Xeon(R) CPU E5-2680 v3, GPU Tesla K40c<br>

- for Pull requests:
  - make tests
  - example simple model CPU & GPU
  - example noise CPU & GPU
  - example homogeneous_acoustic GPU (w/ NB_RUNS_ACOUSTIC_GPU 2)
  - example homogeneous_acoustic GPU (w/ subsamp_seismos 2)
  - example cavity CPU & GPU
  - example fault tpv5 CPU & GPU
  - example fault tpv102 CPU & GPU
  - example small adjoint multiple sources CPU & GPU
  - example homogeneous_halfspace kernel CPU & GPU
  - example waterlayered_poroelastic CPU
  - example waterlayered_halfspace CPU

[**Azure**](https://dev.azure.com/danielpeter22/SPECFEM3D/_build)<br>
[![Azure Status](https://dev.azure.com/danielpeter22/SPECFEM3D/_apis/build/status/geodynamics.specfem3d?branchName=devel)](https://dev.azure.com/danielpeter22/SPECFEM3D/_build/latest?definitionId=5&branchName=devel)<br>
OS: Ubuntu latest (20.04.3)

- for Pull requests:
  - compilation w/ GCC 7, 9 and 10
  - compilation w/ CUDA 10 and 11
  - example meshfem3D_examples/simple_model

***

status  |legend|
--------|------|
:heavy_check_mark: | done |
:thumbsup: | agree, would be nice to have |
:wrench: | work in progress... |
:cloud_with_rain: | waiting for sunnier days |
:zzz: | hibernating |
