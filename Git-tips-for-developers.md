<div id="table-of-contents">
<h3>Table of Contents</h3>
<div id="text-table-of-contents">
<ul>
<li><a href="#sec-1">Git repository setup</a>
<ul>
<li><a href="#sec-1-1">1.1. Git set up</a></li>
<li><a href="#sec-1-2">1.2. Fork a repository</a></li>
<li><a href="#sec-1-3">1.3. Clone your fork onto your local machine</a></li>
<li><a href="#sec-1-4">1.4. Configure remotes so that you can pull in updates from the original repository</a></li>
<li><a href="#sec-1-5">1.5. Setup a tracking branch for the devel branch on your GitHub repository</a></li>
</ul>
</ul>

<ul>
<li><a href="#sec-2">Develop new contributions</a>
<ul>
<li><a href="#sec-2-1">2.1. Make the changes</a></li>
<li><a href="#sec-2-2">2.2. Commit your changes to your local devel branch</a></li>
<li><a href="#sec-2-3">2.3. Check that your local devel branch is in sync with upstream/devel</a>
<ul>
<li><a href="#sec-2-3-1">2.3.1. Fetch the changes</a></li>
<li><a href="#sec-2-3-2">2.3.2. See what has changed</a></li>
<li><a href="#sec-2-3-3">2.3.3. Merge the potential changes</a></li>
<li><a href="#sec-2-3-4">2.3.4. Push your development to your forked github repository</a></li>
</ul>
</li>
</ul>
</ul>

<ul>
<li><a href="#sec-3">Submit your new contributions to the upstream (geodynamics) repository</a>
<ul>
<li><a href="#sec-3-1">3.1. Make a pull request from your github page of your forked specfem3d</a></li>
<li><a href="#sec-3-2">3.2. Await decision from the code maintainers</a></li>
</ul>
</ul>

<ul>
<li><a href="#sec-4">Modifying the EXAMPLES</a>
</ul>

<ul>
<li><a href="#sec-5">Suggestions of things to modify on this Wiki page in the future</a>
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

This is done in a web browser, see (<https://help.github.com/articles/fork-a-repo>)

### <a id="sec-1-3"></a> 1.3. Clone your fork onto your local machine 

    $ git clone --recursive https://github.com/johndoe/specfem3d.git SPECFEM3D

Not that the *recursive* is for cloning the submodules (the examples in this case).

### <a id="sec-1-4"></a> 1.4. Configure remotes so that you can pull in updates from the original repository 

    $ cd SPECFEM3D
    $ git remote add upstream https://github.com/geodynamics/specfem3d.git

    $ git fetch upstream
    From https://github.com/geodynamics/specfem3d
     * [new branch]      coupling_vadim -> upstream/coupling_vadim
     * [new branch]      devel      -> upstream/devel
     * [new branch]      master     -> upstream/master
     * [new branch]      update_temporary -> upstream/update_temporary

### <a id="sec-1-5"></a> 1.5. Setup a tracking branch for the devel branch on your GitHub repository 

This is because when you clone a repository, it generally automatically creates a master branch that tracks origin/master (see [Git Book - Git Branching - Remote branching](http://git-scm.com/book/en/git-branching-remote-branches#Tracking-Branches)). You need to set up a tracking branch for devel:

    $ git checkout --track origin/devel

# <a id="sec-2"></a> Develop new contributions 


### <a id="sec-2-1"></a> 2.1. Make the changes 
- Check that you are in your devel branch

        $ git branch
        * devel
        master
		
- Modify the code.

        $ cd SPECFEM3D/utils/Cluster/pbs/

- Edit some file.

- Then check status

        $ git status
        # On branch devel
        # Changes not staged for commit:
        #   (use "git add <file>..." to update what will be committed)
        #   (use "git checkout -- <file>..." to discard changes in working directory)
        #
        #       modified:   go_generate_databases_pbs.bash
        #
        no changes added to commit (use "git add" and/or "git commit -a")

### <a id="sec-2-2"></a> 2.2. Commit your changes to your local devel branch

    $ git add go_generate_databases_pbs.bash
    $ git commit -a -m "Change first line of go_generate_databases_pbs.bash"
    [feature24 f618395] Change first line of go_generate_databases_pbs.bash
     1 file changed, 2 insertions(+), 2 deletions(-)

Note: You can use " git commit -a " without the -m option to ask Git to open an editor for you, in which you can type your commit message (very useful if the message is long and/or if you want to type several lines for instance). The editor used is the one that is defined by the EDITOR variable in your .bashrc or .cshrc file. (e.g. setenv EDITOR vim  or similar)

Note: You can use " git commit -a --amend " to fix commits that included accidental changes. (Just do not do it on commits that are already merged to devel.) Beware that
git commit --amend on the merge commit will not work correctly. First, being a merge, it really shouldn't contain "extra" changes besides the merging. Second, you shouldn't amend commits that are already public (or at least, in the main repo).

    $ git status
    # On branch devel
    nothing to commit, working directory clean

### <a id="sec-2-3"></a> 2.3. Check that your local devel branch is in sync with upstream/devel 

- <a id="sec-2-3-1"></a> Fetch the changes 

        $ git fetch upstream

- <a id="sec-2-3-2"></a> See what has changed 

        $ git diff devel upstream/devel

- <a id="sec-2-3-3"></a> Merge the potential changes 

        $ git branch
        * devel
         master
        $ git merge upstream/devel

- <a id="sec-2-6-4"></a> Push your development to your forked GitHub repository 

        $ git push origin devel
        Counting objects: 22, done.
        Delta compression using up to 8 threads.
        Compressing objects: 100% (6/6), done.
        Writing objects: 100% (6/6), 503 bytes | 0 bytes/s, done.
        Total 6 (delta 5), reused 0 (delta 0)
        To git@github.com:johndoe/specfem3d.git
           4ba0960..f618395  devel -> devel

# <a id="sec-3"></a> Submit your new contributions to the upstream (geodynamics) repository

### <a id="sec-3-1"></a> 3.1. Make a pull request from GitHub page of your forked specfem3d 

-   Go to your forked repository

-   Click "Pull Request"

-   Click "New Pull Request"

-   Create a pull-request to push the changes from johndoe:devel into geodynamics:devel
    Note that you are not pushing the johndoe:devel branch into the
    geodynamics/devel branch but into **geodynamics:devel**. 

-   Check that the message says "Able to merge - These branches can
    be automatically merged"

-   Click "Click to create pull request for this comparison".

### <a id="sec-3-2"></a> 3.2. Await decision from the code maintainers 

Current SPECFEM3D code maintainers are: Matthieu, Dimitri, Daniel and David.

# <a id="sec-4"></a> Modifying the EXAMPLES

It is OK to keep a single copy of the EXAMPLES even if we have a "devel" and a "master" branch
for the source code because
the parent repo records the commit id of the submodule
to use. When you clone master, you get the commit for EXAMPLES that
master wants (without the new parameter in Par_file). When you clone
devel, you get the commit for EXAMPLES that devel wants (with the new
parameter). 

----------------------
WAY 1 (from Elliott):
----------------------

The EXAMPLES are maintained on a different repo at CIG.
To modify them, there are a couple extra steps you need to do because the EXAMPLES are in a submodule. An important thing to note is that submodules are completely independent repositories. From the outer repository, the submodule just appears "dirty" if you've made changes to it. From the submodule, the outer repository may as well not exist. This independence is important, though, because it ensures that everything is in the state you expect when you clone. This independence has some consequences, though:

Firstly, you do not get a branch when you clone recursively. Instead you get the commit that the parent repository says you should get. So if you want to update master of the submodule, you need to explicitly check out master.

Second, to commit to the submodule, you need to be in that directory.

Third, after committing to the submodule, you need to update the outer repository as well.

That explanation might be a bit confusing, so I'll try to explain it in commands:

git clone --recursive ...

cd EXAMPLES/

\# By default, we will have commit <123456> because the outer repository
\#  said that's what it wants.
\# Instead, we checkout master here, because we want to update the
\#  branch for everyone.
git checkout -b origin/master master

\# Edit something
vim something...

\# Commit
git commit -a

\# Put the updated examples are on the CIG servers. You will need to
\# find out the correct username and password for this, since it's on
\# CIG, not GitHub.
git push origin master

\# Now the central EXAMPLES repository has our changes, but the outer
\# repository (SPECFEM2D or SPECFEM3D) does not know about them.

cd ..

\# Record the new commit that should be used with the outer repo:
git add EXAMPLES

\# Commit
git commit -m "Updates EXAMPLES with new example <xyz>"

\# Send update to GitHub
git push origin devel


One last question you might have is, why am I pushing to the master branch on EXAMPLES? Wouldn't that change the master branch of SPECFEM3D/SPECFEM2D?

The answer is no, because the two repositories are independent. In the master branch of SPECFEM3D, it says "I want commit 123", but in the devel branch, it might say "I want commit 456".

----------------------
WAY 2 (from David):
----------------------

I don't have a graceful way of doing it yet. The problem is that the examples are a submodule hosted at CIG not on GitHub. What I ended up doing is:

1. I cloned the examples submodule separately
git clone git@vcs.geodynamics.org:specfem2d_examples

2. I then made the changes in the master branch of the examples

3. git push origin master


# <a id="sec-5"></a> Suggestions of things to modify on this Wiki page in the future

Here is a list of suggestions to make the Wiki easier to use for people who are not familiar with GIT, i.e. many of us:

- describe how to download and install "hub" instead of "git", and use it instead (typically defining an alias "alias git hub" in your .bashrc or .cshrc to make this automatic). Encourage people to switch to it. Explain that this can be used to do all the steps described in this Wiki from the command line instead of having to connect to the GitHub web site. Then, give the syntax of the commands to type in order to do that.

- create a copy of Section 2 that would contain only the absolute minimum number of commands to type; keep the current Section 2 as well but make it Section 3; i.e., start with a simpler version in which all the optional commands are removed, and then have a second version of the Section with all the optional commands that people may want to use as well (by optional I mean suppressing all "git status", "git branch" and so on)

- try to come up with a version of the current 3.1 ("Make a pull request from GitHub page") that could be done entirely from the command line without having to switch to the GitHub page; it would be much easier; asking people to switch is a bit confusing

- try to distinguish what needs to be done once and for all and what should be done daily; in other words, the current version of the page does not say what to do with the cloned repo after completing 3.2 "Await decision from the code maintainers"; in 3.2, we should say that awaiting means waiting for an automatic email saying "Your change has been merged"; but then let us also add a new 3.3 (or 4.0) that would tell people what to do the next day or a few days later, when they want to work on the code again, i.e.:

  0/ no need to redo anything on your GitHub web page; no need to fork the repo again; no need to clone it again

  1/ just type this: .............. to update your local repo

  2/ edit your local files and make changes again

  3/ type this: ............. to commit your new changes
(ideally, for 3/ come up with a command-line solution without any need to go to the GitHub web page; as in my comment above)

  4/ wait for an email telling you that your changes have been accepted and merged

This way, in everyday work people will only need to use these three steps and wait for an email; which is then as simple as the SVN way: svn update when you arrive at the office, work on your local stuff, svn update again and svn commit when you are done.

- create a Section 5 addressing what to do when you are done committing your local changes but your request has not been approved yet, i.e. you have not received the automatic email yet; can you keep working on the code anyway in the meantime? (the answer is yes I guess, if you do not commit anything). But can they keep committing again even if the first changes have not been approved yet?

- tell people that there is no need to ever delete their cloned repos on their GitHub web page; or, if they need to delete them in some cases, tell them when and why.

