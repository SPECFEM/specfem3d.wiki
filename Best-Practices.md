&nbsp;

### Table of Contents

[Introduction](Best-Practices#introduction) <br>
[General considerations](Best-Practices#general-considerations) <br>
&nbsp; &nbsp;  [Use _issues_ to discuss any intended modifications](Best-Practices#use-issues-to-discuss-any-intended-modifications) <br>
&nbsp; &nbsp;  [Document your code](Best-Practices#document-your-code) <br>
&nbsp; &nbsp;  [Coding style](Best-Practices#coding-style) <br>
[Git tips for developers](Best-Practices#git-tips-for-developers) <br>
[Git tips for maintainers](Best-Practices#git-tips-for-maintainers) <br>


# Introduction

This page gather instructions for developers to contribute in a clean and smooth way to the SPECFEM3D package. These are, in general, not new rules to those familiar with software development.

# General considerations

### Use _issues_ to discuss any intended modifications
GitHub provides a system to track issues. It should be a central place to monitor SPECFEM3D evolution. In particular:
* Report bug as they occur.
* Plan modifications.

### Document your code
Any new code should be fully Doxygen commented. If you have some free time, feel free to comment any code you modify.

### Coding style
Be consistent with the file you are modifying. It might be best to keep line length under a reasonable number (80, 100? -- to be determined).


### External tools and libraries
Important note for all developers: we should never use Release Candidate (rc) versions of any external package used by the SPECFEM codes, only stable versions. For instance, regarding SCOTCH, please do not use e.g. scotch_6.0.1rc2 but rather a stable version such as scotch_5.1.12b.

# Git tips for developers

We adopt an [Integration-Manager workflow](Git-Workflow#git-workflow-and-branches) which requires some attention for developers to contribute to. Tips and helpful commands useful for SPECFEM developers are described on the [Git tips for developers](Git-tips-for-developers) page.


# Git tips for maintainers

Maintainers of the SPECFEM packages find tips and helpful commands on the [Git tips for maintainers](Git-tips-for-maintainers) page.