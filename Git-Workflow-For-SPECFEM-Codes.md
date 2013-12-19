&nbsp;

### Table of Contents

- [Introduction](Git-Workflow-For-SPECFEM-Codes#introduction)
- [Repositories](Git-Workflow-For-SPECFEM-Codes#repositories)
- [Users and Permissions](Git-Workflow-For-SPECFEM-Codes#users-and-permissions)
- [Initial Set up for Developers](Git-Workflow-For-SPECFEM-Codes#initial-set-up-for-developers)
- [Typical Process for Contributing Code](Git-Workflow-For-SPECFEM-Codes#typical-process-for-contributing-code)
- [Branches of the Central Repository](Git-Workflow-For-SPECFEM-Codes#branches-of-the-central-repository)
- [Wiki and Issue tracking](Git-Workflow-For-SPECFEM-Codes#wiki-and-issue-tracking)
	- [Development Tracking: Issue Fixing and Feature Development](Git-Workflow-For-SPECFEM-Codes#development-tracking-issue-fixing-and-feature-development)
	- [Wiki: The Developer Manual](Git-Workflow-For-SPECFEM-Codes#wiki-the-developer-manual)
- [Git References](Git-Workflow-For-SPECFEM-Codes#git-references)
- [GUI for git](Git-Workflow-For-SPECFEM-Codes#gui-for-git)


# Introduction

The workflow we are using follows the [Integration-Manager Workflow](http://git-scm.com/book/en/Distributed-Git-Distributed-Workflows#Integration-Manager-Workflow). This document summarizes this workflow and describes the specifics of using it on [Github](https://github.com/). This is also referred to as the [Fork& Pull Model](https://help.github.com/articles/using-pull-requests#fork--pull). This is an adaptation of the gitflow model which is based on the [original article by Vincent Driessen](http://nvie.com/posts/a-successful-git-branching-model/) and used for instance in the [petsc](https://bitbucket.org/jkyle/git-flow-tutorial) project.

# Repositories

We are using GitHub to host our git repositories. There are three types of repositories:

-   Repositories hosted on GitHub:    
    -   The **central (blessed) repository**.
    
    -   The **developers's** public repositories.

-   Each developer will have their own **private repositories** hosted on their local machines

# Users and Permissions

They are two sets of users of the repositories: **maintainers** and **developers**. What differentiates them is their permissions on the central repository:

-   Maintainers have push-pull access.

-   Developers only have pull access.

# Initial Set up for Developers

Assuming that the central repository has been set up, the first time a developer wants to contribute he or she needs to set up their GitHub and private repositories with these two steps (See [Fork A Repo](https://help.github.com/articles/fork-a-repo)):

1.  Fork the central repository to create his or her GitHub repository.

2.  Clone his or her GitHub repository locally on their own machines.

# Typical Process for Contributing Code

After the initial set up, a typical process for a developer to contribute code is (see [Integration-Manager workflow in Pro Git boook](http://git-scm.com/book/en/Distributed-Git-Distributed-Workflows#Integration-Manager-Workflow)).

1.  The contributor fetches the latest changes from the central repository to their local, private repository.

2.  The contributor makes changes on their private repository.

3.  The contributor pushes the changes to their GitHub repository (See [Pushing to a remote](https://help.github.com/articles/pushing-to-a-remote)).

4.  The contributor initiates a [pull-request](https://help.github.com/articles/using-pull-requests#fork--pull) for their changes.

5.  The maintainer pulls the changes to where it is automatically tested with [buildbot](http://specbot.princeton.edu:8010/waterfall).

6.  If the changes pass the tests, the maintainer pushes the changes to the central repository otherwise the contributor is asked to fix the problems.

# Branches of the Central Repository

Mainly following the workflow described in [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/), the central repository will have two sets of branches: **permanent** branches and **temporary** branches. The lifespan of a temporary branch will be the lifespan of the feature, the issue or the bug they were created for addressing.

-   Permanent branches
    
    -   master: 
        
        -   the production code: latest stable release.
        
        -   the previous releases of the  production code.
    
    -   devel: the latest development that have been contributed and tested by the buildbot system.
    
    -   QA (Quality Assurance): This is the branch where the maintainer will put changes sent by a developer so that they get tested by buildbot.

-   Temporary branches: 
    
    -   pre-release: this is where a new set of feature will be tested by developers before the new features are pushed to the master branch.
    
    -   bug-fixes: When a bug is detected it will be fixed in that branch.

# Wiki and Issue tracking

GitHub provides a Wiki and simple issue tracking software. 

## Development Tracking: Issue Fixing and Feature Development

The [issue tracker](https://github.com/features/projects/issues) in the GitHub interface lets us track the issues being fixed and enhancements being made by assigning different labels to issues. We will reserve the label:

-   *enhancement* for feature development.

-   *bug* for issue fixing.

## Wiki: The Developer Manual

The Wiki is intended to be used as a developer manual and should only contain entries related to the computer science part of the developments. It is not intended as a replacement to the user manual.
The Wiki is on the central repository. 
Anyone with pull access to the central repository is allowed to make changes to the Wiki. 
Note that the Wiki is itself a git repository that you can clone locally, modify with your favorite Markdown editor and push your changes to the remote server.

# Git References

-   [Pro Git online book](http://git-scm.com/book)

-   [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/)

-   [git-flow-tutorial on bitbucket](https://bitbucket.org/jkyle/git-flow-tutorial)

# GUI for git

-   GUI specific to GitHub
    
    -   [GitHub Mac](http://mac.github.com/)
    
    -   [GitHub Windows](http://windows.github.com/)

-   Linux: git-gui and gitk.

-   [Source Tree](http://www.sourcetreeapp.com/).

-   [The Pro Git Book gives a list of GUIs](http://git-scm.com/downloads/guis)