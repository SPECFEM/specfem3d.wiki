Table of Contents
=================

- [Best Practices](#best-practices)
  - [Use *issues* to discuss any intended modifications](#use-issues-to-discuss-any-intended-modifications)
  - [Document your code](#document-your-code)
  - [Coding style](#coding-style)
  - [External tools and libraries](#external-tools-and-libraries)
  - [MPI](#mpi)

Best Practices
==============

Use *issues* to discuss any intended modifications
--------------------------------------------------

GitHub provides a system to track issues. It should be a central place to monitor SPECFEM3D evolution. In particular:

-   Report bug as they occur.

-   Plan modifications.

Document your code
------------------

Any new code should be fully Doxygen commented. If you have some free time, feel free to comment any code you modify.

Coding style
------------

Be consistent with the file you are modifying. It might be best to keep line length under a reasonable number (80, 100? – to be determined).

External tools and libraries
----------------------------

Important note for all developers: we should never use Release Candidate (rc) versions of any external package used by the SPECFEM codes, only stable versions. For instance, regarding SCOTCH, please do not use e.g. scotch\\<sub>6</sub>.0.1rc2 but rather a stable version such as scotch\\<sub>5</sub>.1.12b.

MPI
---

When programming new features or routines for SPECFEM3D or SPECFEM3D\\<sub>GLOBE</sub>, if you need to use MPI, please do not call MPI directly but rather use the wrapper routines that you will find in file src/shared/parallel.f90.

