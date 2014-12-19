Table of Contents
=================

- [Best Practices](#best-practices)
  - [Use *issues* to discuss any intended modifications](#use-issues-to-discuss-any-intended-modifications)
  - [Document your code](#document-your-code)
  - [Coding style](#coding-style)
  - [External tools and libraries](#external-tools-and-libraries)
  - [MPI](#mpi)


- [Wiki and Issue tracking](#wiki-and-issue-tracking)
  - [Development Tracking: Issue Fixing and Feature Development](#development-tracking-issue-fixing-and-feature-development)
  - [Wiki: The Developer Manual](#wiki-the-developer-manual)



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



Wiki and Issue tracking
=======================

GitHub provides a Wiki and simple issue tracking software.

Development Tracking: Issue Fixing and Feature Development
----------------------------------------------------------

The [issue tracker](https://github.com/features/projects/issues) in the GitHub interface lets us track the issues being fixed and enhancements being made by assigning different labels to issues. We will reserve the label:

-   *enhancement* for feature development.

-   *bug* for issue fixing.

Wiki: The Developer Manual
--------------------------

The Wiki is intended to be used as a developer manual and should only contain entries related to the computer science part of the developments. It is not intended as a replacement to the user manual. The Wiki is on the central repository. Anyone with pull access to the central repository is allowed to make changes to the Wiki. Note that the Wiki is itself a git repository that you can clone locally, modify with your favorite Markdown editor and push your changes to the remote server.


