&nbsp;

### Table of Contents

* [Merging via the Web Interface from GitHub](Git-tips-for-maintainers#merging-via-the-web-interface-from-github)

* [Merging via command line.](Git-tips-for-maintainers#merging-via-command-line)
  * [setup your local repository](#sec-2-0)
  * [2.1. if you don't already have one, create a tracking branch for origin/QA](#sec-2-1)
  * [2.2. make sure your clone is up to date](#sec-2-2)
  * [2.3. create a new local branch from QA](#sec-2-3)
  * [2.4. pull the changes from contributor's fork branch into the new, local branch](#sec-2-4)
  * [2.5. merge the changes and update the server](#sec-2-5)
  * [2.6. delete the branch](#sec-2-6)
  * [2.7. wait for the buildbot to run test on the changes](#sec-2-7) 
  * [2.8. merge new changes into devel](#sec-2-8) 
  * [2.9. eventually, merge the changes into the master branch](#sec-2-9)


# Merging via the Web Interface from GitHub
**Note: I find that merging via the command line leads to simpler Network graph, which in turns makes it easier to understand the history. I suggest that we always merge using the command line.**
-   Click on the link from the e-mail e.g. https://github.com/geodynamics/specfem2d/pull/11
-   Make sure that the pull request is into geodynamics:QA
    -   In that case it is not: the developer has request a merge into geodynamics:devel
![nil](figures/WrongBranch.png)
-   You can either
    1.  ask the developer to change his/her pull request to point to the right branch
[Changing The Branch Range and Destination Repository](https://help.github.com/articles/using-pull-requests#changing-the-branch-range-and-destination-repository)
   2.  make the change yourself via the command line.

# Merging via command line.

The web site gives you the steps to merge through the command line. But you have to be careful to change the remote branch **devel** into the remote branch **QA** in the instructions. 

Note that you have to have a **clone** of the main repository, not a fork.
![nil](figures/MergingThroughTheCommandLine.png)

### <a id="sec-2-0"></a> setup your local repository

To create a **clone** of the main repository

       $ git clone --recursive https://github.com/geodynamics/specfem3d.git

Check that remote permissions are correct

       $ git remote -v
       origin	https://github.com/geodynamics/specfem3d.git (fetch)
       origin	https://github.com/geodynamics/specfem3d.git (push)

Fetch all branches

       $ git fetch

Checkout branches devel and QA

       $ git checkout --track origin/devel
       $ git checkout --track origin/QA

List all branches

       $ git branch -a
       * QA
         devel
         master
         remotes/origin/HEAD -> origin/master
         remotes/origin/QA
         remotes/origin/coupling_vadim
         remotes/origin/devel
         remotes/origin/master
         remotes/origin/sunflower
         remotes/origin/update_temporary


### <a id="sec-2-1"></a> 2.1. if you don't already have one, create a tracking branch for origin/QA

        $ git checkout --track origin/QA

### <a id="sec-2-2"></a> 2.2. make sure your clone is up to date.

        $ git pull

### <a id="sec-2-3"></a> 2.3. create a new local branch from QA

  This creates a new local branch **new-contrib** derived from current branch QA

        $ git checkout -b new-contrib QA

### <a id="sec-2-4"></a> 2.4. pull the changes from contributor's fork branch into the new, local branch

  This pulls the changes from the developer's fork branch mpbl:devel into the new, local branch **new-contrib**

        $ git pull git@github.com:mpbl/specfem3d.git devel

### <a id="sec-2-5"></a> 2.5. merge the changes and update the server

        $ git checkout QA
        $ git merge new-contrib
        $ git push origin QA

### <a id="sec-2-6"></a> 2.6. delete the branch

        $ git branch -d new-contrib

### <a id="sec-2-7"></a> 2.7. wait for the buildbot to run tests on the changes

 To be done. QA will automatically be tested with buildbot (http://specbot.princeton.edu:8010/waterfall).

### <a id="sec-2-8"></a> 2.8. merge new changes into devel

If the changes don't pass the tests, tell the developer to fix the problems.

If the changes pass the tests:
  -   bring the changes into the devel branch.
      -   if you don't have a local devel branch, create one

              $ git checkout --track origin/devel

      -   otherwise switch to your local branch

              $ git checkout devel

  -   merge the changes from QA

          $ git merge QA

  -   push the changes

          $ git push origin devel


### <a id="sec-2-9"></a> 2.9. eventually, merge the changes into the master branch

            $ git checkout master
            $ git merge devel
            $ git push origin master