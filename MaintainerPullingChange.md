<div id="table-of-contents">
<h2>Table of Contents</h2>
<div id="text-table-of-contents">
<ul>
<li><a href="#sec-1">1. Merging via the Web Interface from GitHub</a></li>
<li><a href="#sec-2">2. Merging via command line.</a></li>
</ul>
</div>
</div>

# Merging via the Web Interface from GitHub

-   Click on the link from the e-mail e.g. https://github.com/geodynamics/specfem2d/pull/11
-   Make sure that the pull request is into geodynamics:QA
    -   In that case it is not: the developer has request a merge into geodynamics:devel
![nil](figures/WrongBranch.png)
-   You can either
    1.  ask the developer to change his/her pull request to point to the right branch
[Changing The Branch Range and Destination Repository](https://help.github.com/articles/using-pull-requests#changing-the-branch-range-and-destination-repository)
   2.  make the change yourself via the command line.

# Merging via command line.
-   The web site gives you the steps to merge through the command
    line. But you have to be careful to change the remote branch devel
    into the remote branch QA in the instructions. Note that you have to have a **clone** of the repository, not a fork.
![nil](figures/MergingThroughTheCommandLine.png)
-   make sure your clone is up to date.

        git pull

-   If you don't already have one, create a tracking branch for origin/QA

        git checkout --track origin/QA

-   Create a new local branch xiezhinan-devel from QA

        git checkout -b xiezhinan-devel QA

-   Pull the changes from xiezhinan:devel into the new, local, branch xiezhinan-devel

        git pull git@github.com:xiezhinan/specfem2d.git devel

-   Merge the changes and update the server

        git checkout QA
        git merge xiezhinan-devel
        git push origin QA

-   delete the branch

        git branch -d xiezhinan-devel

-   Wait for the buildbot to run test on the changes.

-   If the changes don't pass the tests, tell the developer to fix the problems.

-   If the changes pass the tests:
    -   bring the changes into the devel branch.
        -   if you don't have a local devel branch, create one

                git checkout --track origin/devel

        -   otherwise switch to your local branch

                git checkout devel

    -   merge the changes from QA

            git merge QA

    -   push the changes

            git push origin devel

    -   eventually, merge the changes into the master branch.

            git checkout master
            git merge devel
            git push origin master
