<div id="table-of-contents">
<h3>Table of Contents</h3>
<div id="text-table-of-contents">
<ul>
<li><a href="#sec-1">Git repository setup</a>
<ul>
<li><a href="#sec-1-1">1.1. Git set up</a></li>
<li><a href="#sec-1-2">1.2. Fork a repository</a></li>
<li><a href="#sec-1-3">1.3. Clone my fork onto your local machine</a></li>
<li><a href="#sec-1-4">1.4. Configure remotes so that you can pull in updates from the original repository</a></li>
<li><a href="#sec-1-5">1.5. Setup a tracking branch for the devel on my GitHub repository</a></li>
</ul>
</ul>

<ul>
<li><a href="#sec-2">Develop new contributions</a>
<ul>
<li><a href="#sec-2-1">2.1. Create a feature branch for my developments</a></li>
<li><a href="#sec-2-2">2.2. Make the changes</a></li>
<li><a href="#sec-2-3">2.3. Commit change to feature branch local repository</a></li>
<li><a href="#sec-2-4">2.4. Merge feature branch (feature24) branch into our local devel branch</a></li>
<li><a href="#sec-2-5">2.5. Delete feature24 branch</a></li>
<li><a href="#sec-2-6">2.6. Check that my local devel branch is in sync with upstream/devel</a>
<ul>
<li><a href="#sec-2-6-1">2.6.1. fetch the changes</a></li>
<li><a href="#sec-2-6-2">2.6.2. see what has changed</a></li>
<li><a href="#sec-2-6-3">2.6.3. merge the potential changes</a></li>
<li><a href="#sec-2-6-4">2.6.4. push my development to my forked github repository</a></li>
</ul>
</li>
</ul>
</ul>

<ul>
<li><a href="#sec-3">Submit your new contributions to "official" SPECFEM3D version</a>
<ul>
<li><a href="#sec-3-1">3.1. make pull request from my github page of my forked specfem3d</a></li>
<li><a href="#sec-3-2">3.2. await decision from the code maintainers</a></li>
</ul>
</ul>

<ul>
<li><a href="#sec-4">4. Remarks</a></li>
</ul>
</div>
</div>

# <a id="sec-1"></a> Git repository setup 

The examples use a fictitious user named _John Doe_ whose github user name is _johndoe_.

### <a id="sec-1-1"></a> 1.1. Git set up 

See [Git Book - Getting Started - First-Time Git Setup](http://git-scm.com/book/en/getting-started-first-time-git-setup).

From your local machine, tell git who you are (see ~/.gitconfig)

    $ git config --global user.name "John Doe"
    $ git config --global user.email john.doe@gmail.com

note: this is only necessary once

### <a id="sec-1-2"></a> 1.2. Fork a repository 

this is done in a web browser, see (<https://help.github.com/articles/fork-a-repo>)

### <a id="sec-1-3"></a> 1.3. Clone my fork onto your local machine 

    $ git clone --recursive https://github.com/johndoe/specfem3d.git SPECFEM3D

Not that the *recursive* is for cloning the submodules (the examples
in our case).

### <a id="sec-1-4"></a> 1.4. Configure remotes so that you can pull in updates from the original repository 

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

### <a id="sec-1-5"></a> 1.5. Setup a tracking branch for the devel on my GitHub repository 

This is because when you clone a repository, it generally automatically creates a master branch that tracks origin/master (see [Git Book - Git Branching - Remote branching](http://git-scm.com/book/en/git-branching-remote-branches#Tracking-Branches)). You need to set up a tracking branch for devel:

    $ git checkout --track origin/devel


# <a id="sec-2"></a> Develop new contributions 

In the following, we create a new local branch for development. This might not be necessary for smaller code changes and could possibly be done directly on your local devel branch.

### <a id="sec-2-1"></a> 2.1. Create a feature branch for my developments 

Say we want to work on a new feature called feature24

    $ git checkout -b feature24
    Switched to a new branch 'feature24'

### <a id="sec-2-2"></a> 2.2. Make the changes 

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

### <a id="sec-2-3"></a> 2.3. Commit change to feature branch local repository 

    $ git add go_generate_databases_pbs.bash
    $ git commit -m "Change first line of go_generate_databases_pbs.bash"
    [feature24 f618395] Change first line of go_generate_databases_pbs.bash
     1 file changed, 2 insertions(+), 2 deletions(-)

    $ git status
    # On branch feature24
    nothing to commit, working directory clean

### <a id="sec-2-4"></a> 2.4. Merge feature branch (feature24) branch into our local devel branch 

    $ git checkout devel
    Switched to branch 'devel'
    $ git merge feature24
    Updating 4ba0960..f618395
    Fast-forward
     utils/Cluster/pbs/go_generate_databases_pbs.bash | 4 ++--
     1 file changed, 2 insertions(+), 2 deletions(-)

### <a id="sec-2-5"></a> 2.5. Delete feature branch 

    $ git branch -d feature24
    Deleted branch feature24 (was f618395).

### <a id="sec-2-6"></a> 2.6. Check that my local devel branch is in sync with upstream/devel 

- <a id="sec-2-6-1"></a> fetch the changes 

        $ git fetch upstream

- <a id="sec-2-6-2"></a> see what has changed 

        $ git diff devel upstream/devel

- <a id="sec-2-6-3"></a> merge the potential changes 

        $ git branch
        * devel
         master
        $ git merge upstream/devel

- <a id="sec-2-6-4"></a> push my development to my forked github repository 

        $ git push origin devel
        X11 forwarding request failed on channel 0
        Counting objects: 22, done.
        Delta compression using up to 8 threads.
        Compressing objects: 100% (6/6), done.
        Writing objects: 100% (6/6), 503 bytes | 0 bytes/s, done.
        Total 6 (delta 5), reused 0 (delta 0)
        To git@github.com:luet/specfem3d.git
           4ba0960..f618395  devel -> devel

# <a id="sec-3"></a> Submit your new contributions to "official" SPECFEM3D version 

### <a id="sec-3-1"></a> 3.1. make pull request from my github page of my forked specfem3d 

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

### <a id="sec-3-2"></a> 3.2. await decision from the code maintainers 

current SPECFEM3D code maintainers are: Matthieu, Dimitri, Daniel and David.

# <a id="sec-4"></a> Remarks 

git can be used either through https or ssh. Ssh is easier to configure for passwordless.

- Not sure why you need to do that:

  check settings for https

         $ git remote -v
         origin    https://github.com/johndoe/specfem3d.git (fetch)
         origin    https://github.com/johndoe/specfem3d.git (push)
         upstream    https://github.com/geodynamics/specfem3d.git (fetch)
         upstream    https://github.com/geodynamics/specfem3d.git (push)

  note: the following setting was critical

        $ git remote set-url origin https://johdoe@github.com/johdoe/specfem3d.git

- Not sure where this enters the workflow:

        $ git show-ref master
        fa99f77f37e1915ce43297ceecab198e7b1d7b65 refs/heads/master
        4ba09603f72cf6d7df64fbfbdeda2838f826d980 refs/remotes/origin/master
        4ba09603f72cf6d7df64fbfbdeda2838f826d980 refs/remotes/upstream/master