# Development plan

## SPECFEM3D_Cartesian
last update: March, 2021


| Feature | Priority | Timeline | Status | Version |
----------|----------|----------|------|-----|
| GPU rate&state friction | medium | 2021-03 | [100%] :heavy_check_mark: | version 3.0 |
| waterlayered_halfspace/ misses GPU output for acoustic domains | medium | - | :cloud_with_rain: | version 3.0 |
| HIP version | medium | Q1 2021 | [50%] :wrench: | version 3.0 |
| local time stepping     | medium | Q2 2021 | [25%] :cloud_with_rain: :thumbsup: |
| time-reversal simulation (by Zoe) | high | Q1 2021 | :thumbsup: |
| add inversion example | medium | - | :cloud_with_rain: |
| poroelastic attenuation | medium | - | :cloud_with_rain: |
| incorporate utils/CPML meshing | low | - | :zzz: |
| power law attenuation | low | - | - |
| PML on GPU | low | - | - |
| undo_att & PML for kernels | low | - | - |
| simplify split-node meshing for surfaces | low | - | - |
| higher-order time scheme symplectic | low | - | - |
| OpenCL version | low | - | - |

***

| Issue | Priority | Timeline | Status |
----------|----------|----------|------|
| GPU fix tpv5/ example   | medium | 2021-03 | [100%] :heavy_check_mark: |
| GPU check homogeneous_halfspace_HEX8_elastic_no_absorbing/    | medium | - | [10%] :wrench: |
| GPU check homogeneous_halfspace_HEX27_elastic_no_absorbing/   | medium | - | [10%] :wrench: |
| GPU check small_example_coupling_FK_specfem/ | medium | - | [10%] :wrench: |

***

status  |legend|
--------|------|
:heavy_check_mark: | done |
:thumbsup: | agree, would be nice to have |
:wrench: | work in progress... |
:cloud_with_rain: | waiting for sunnier days |
:zzz: | hibernating |

