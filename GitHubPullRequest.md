<div id="table-of-contents">
<h2>Table of Contents</h2>
<div id="text-table-of-contents">
<ul>
<li><a href="#sec-1">1. Carl's note</a>
<ul>
<li><a href="#sec-1-1">1.1. Git set up</a></li>
<li><a href="#sec-1-2">1.2. Fork a repository ()</a></li>
<li><a href="#sec-1-3">1.3. Clone my fork onto your local machine</a></li>
<li><a href="#sec-1-4">1.4. Configure remotes so that you can pull in updates from the original repository</a></li>
<li><a href="#sec-1-5">1.5. Setup a tracking branch for the devel on my GitHub repository</a></li>
<li><a href="#sec-1-6">1.6. Create a feature branch for my developments</a></li>
<li><a href="#sec-1-7">1.7. Make the changes</a></li>
<li><a href="#sec-1-8">1.8. Commit change to feature branch local repository</a></li>
<li><a href="#sec-1-9">1.9. Merge feature branch (feature24) branch into our local devel branch</a></li>
<li><a href="#sec-1-10">1.10. Delete feature24 branch</a></li>
<li><a href="#sec-1-11">1.11. Check that my local devel branch is in sync with upstream/devel</a>
<ul>
<li><a href="#sec-1-11-1">1.11.1. fetch the changes</a></li>
<li><a href="#sec-1-11-2">1.11.2. see what has changed</a></li>
<li><a href="#sec-1-11-3">1.11.3. merge the potential changes</a></li>
<li><a href="#sec-1-11-4">1.11.4. push my development to my forked github repository</a></li>
</ul>
</li>
<li><a href="#sec-1-12">1.12. make pull request from my github page of my forked specfem3d</a></li>
<li><a href="#sec-1-13">1.13. await decision from the code maintainers: Matthieu, Dimitri, Daniel and David.</a></li>
</ul>
</li>
<li><a href="#sec-2">2. Remarks</a></li>
</ul>
</div>
</div>
# Carl's note

> The examples use a fictitious user named _John Doe_ whose github user name is _johndoe_.

## Git set up

See [Git Book - Getting Started - First-Time Git Setup](http://git-scm.com/book/en/getting-started-first-time-git-setup).

From your local machine, tell git who you are (see ~/.gitconfig)

    git config --global user.name "John Doe"
    git config --global user.email john.doe@gmail.com

note: this is only necessary once

## Fork a repository (<https://help.github.com/articles/fork-a-repo>)

[this is done in a web browser]

## Clone my fork onto your local machine

    git clone --recursive https://github.com/johndoe/specfem3d.git SPECFEM3D

Not that the *recursive* is for cloning the submodules (the examples
in our case).

## Configure remotes so that you can pull in updates from the original repository

    $ cd SPECFEM3D
    $ git remote add upstream https://github.com/geodynamics/specfem3d.git
    $ git fetch upstream

    $ git fetch upstream
    From https://github.com/geodynamics/specfem3d
     * [new branch]      QA         -> upstream/QA
     * [new branch]      coupling_vadim -> upstream/coupling_vadim
     * [new branch]      devel      -> upstream/devel
     * [new branch]      master     -> upstream/master
     * [new branch]      update_temporary -> upstream/update_temporary

## Setup a tracking branch for the devel on my GitHub repository

This is because when you clone a repository, it generally automatically creates a master branch that tracks origin/master (see [Git Book - Git Branching - Remote branching](http://git-scm.com/book/en/git-branching-remote-branches#Tracking-Branches)). You need to set up a tracking branch for devel:

    $ git checkout --track origin/devel

## Create a feature branch for my developments

Say we want to work on a new feature called feature24

    $ git checkout -b feature24
    Switched to a new branch 'feature24'

## Make the changes

- Modify the code.

        $ cd SPECFEM3D/utils/Cluster/pbs/

- Edit some file.

- then check status

        $ git status
        # On branch feature24
        # Changes not staged for commit:
        #   (use "git add <file>..." to update what will be committed)
        #   (use "git checkout -- <file>..." to discard changes in working directory)
        #
        #       modified:   go_generate_databases_pbs.bash
        #
        no changes added to commit (use "git add" and/or "git commit -a")

## Commit change to feature branch local repository

    $ git add go_generate_databases_pbs.bash
    $ git commit -m "Change first line of go_generate_databases_pbs.bash"
    [feature24 f618395] Change first line of go_generate_databases_pbs.bash
     1 file changed, 2 insertions(+), 2 deletions(-)

    $ git status
    # On branch feature24
    nothing to commit, working directory clean

## Merge feature branch (feature24) branch into our local devel branch

    calvados:pbs luet$ git checkout devel
    Switched to branch 'devel'
    calvados:pbs luet$ git merge feature24
    Updating 4ba0960..f618395
    Fast-forward
     utils/Cluster/pbs/go_generate_databases_pbs.bash | 4 ++--
     1 file changed, 2 insertions(+), 2 deletions(-)

## Delete feature branch

    calvados:pbs luet$ git branch -d feature24
    Deleted branch feature24 (was f618395).

## Check that my local devel branch is in sync with upstream/devel
- fetch the changes

        calvados:pbs luet$ git fetch upstream
- see what has changed

        git diff devel upstream/devel

- merge the potential changes

        $ git branch
        * devel
         master
         $ git merge upstream/devel

## push my development to my forked github repository

    $ git push origin devel
    X11 forwarding request failed on channel 0
    Counting objects: 22, done.
    Delta compression using up to 8 threads.
    Compressing objects: 100% (6/6), done.
    Writing objects: 100% (6/6), 503 bytes | 0 bytes/s, done.
    Total 6 (delta 5), reused 0 (delta 0)
    To git@github.com:luet/specfem3d.git
       4ba0960..f618395  devel -> devel

## make pull request from my github page of my forked specfem3d

-   go to my forked repository

-   click "Pull Request"

-   click "New Pull Request"

-   create a pull-request to push the changes from origin/devel into upstream/QA
    Note that I am not pushing the origin/devel branch into the
    upstream/devel branch but into **upstream/QA**. This is so that my
    developments can be tested by the buildbot before being committed to
    the devel branch.

-   Check that the message says "Able to merge - These branches can
    be automatically merged"/

-   Click "Clik to create pull request for this comparison".

## await decision from the code maintainers: Matthieu, Dimitri, Daniel and David.

# Remarks

git can be used either through https or ssh. Ssh is easier to configure for passwordless.

- Not sure why you need to do that:

         check settings for https
         pacman1 % git remote -v
         origin    https://github.com/johndoe/specfem3d.git (fetch)
         origin    https://github.com/johndoe/specfem3d.git (push)
         upstream    https://github.com/geodynamics/specfem3d.git (fetch)
         upstream    https://github.com/geodynamics/specfem3d.git (push)

        note: the following setting was critical

        git remote set-url origin https://johdoe@github.com/johdoe/specfem3d.git

- Not sure where this enters the workflow:

        pacman1 % git show-ref master
        fa99f77f37e1915ce43297ceecab198e7b1d7b65 refs/heads/master
        4ba09603f72cf6d7df64fbfbdeda2838f826d980 refs/remotes/origin/master
        4ba09603f72cf6d7df64fbfbdeda2838f826d980 refs/remotes/upstream/master
