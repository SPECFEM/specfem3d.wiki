### Table of Contents
 * [Git repository setup](#git-repository-setup)
     * [Git set up](#git-set-up)
     * [Fork a repository](#fork-a-repository)
     * [Clone your fork locally](#clone-your-fork-locally)
     * [Configure remotes connecting to the original repository](#configure-remotes-connecting-to-the-original-repository)
     * [Setup a tracking branch for the devel branch of your fork](#setup-a-tracking-branch-for-the-devel-branch-of-your-fork)
 * [Develop new contributions](#develop-new-contributions)
     * [Make the changes](#make-the-changes)
     * [Commit your changes locally](#commit-your-changes-locally)
     * [Check that you are in sync with upstream](#check-that-you-are-in-sync-with-upstream)
 * [Submit new contributions upstream (geodynamics)](#submit-new-contributions-upstream-geodynamics)
     * [Make a pull request from your forked GitHub repository page](#make-a-pull-request-from-your-forked-github-repository-page)
     * [Await decision from the code maintainers](#await-decision-from-the-code-maintainers)
 * [Keeping your repository in sync](#keeping-your-repository-in-sync)
 * [Useful aliases](#useful-aliases)
 * [Modifying the Examples](#modifying-the-examples)
 * [Suggestions for SPECFEM programmers (independently of Git)](#suggestions-for-specfem-programmers)
 * [Suggestions for future Wiki changes](#suggestions-for-future-wiki-changes)

# Git repository setup

The examples use a fictitious user named _John Doe_ whose github user name is _johndoe_.

## Git set up

See [Git Book - Getting Started - First-Time Git Setup](http://git-scm.com/book/en/getting-started-first-time-git-setup).

From your local machine, tell git who you are (see ~/.gitconfig)

    $ git config --global user.name "John Doe"
    $ git config --global user.email john.doe@gmail.com

note: this is only necessary once

## Fork a repository

This is done in a web browser, see (<https://help.github.com/articles/fork-a-repo>)

## Clone your fork locally

    $ git clone --recursive https://github.com/johndoe/specfem3d.git SPECFEM3D

Not that the *recursive* is for cloning the submodules (the examples in this case).

## Configure remotes connecting to the original repository

    $ cd SPECFEM3D
    $ git remote add upstream https://github.com/geodynamics/specfem3d.git

    $ git fetch upstream
    From https://github.com/geodynamics/specfem3d
     * [new branch]      coupling_vadim -> upstream/coupling_vadim
     * [new branch]      devel      -> upstream/devel
     * [new branch]      master     -> upstream/master
     * [new branch]      update_temporary -> upstream/update_temporary

## Setup a tracking branch for the devel branch of your fork

This is because when you clone a repository, it generally automatically creates a master branch that tracks origin/master (see [Git Book - Git Branching - Remote branching](http://git-scm.com/book/en/git-branching-remote-branches#Tracking-Branches)). You need to set up a tracking branch for devel:

    $ git checkout --track origin/devel

# Develop new contributions

## Make the changes 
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

## Commit your changes locally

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

## Check that you are in sync with upstream

- Fetch the changes 

        $ git fetch upstream

- See what has changed 

        $ git diff devel upstream/devel

- Merge the potential changes 

        $ git branch
        * devel
         master
        $ git merge upstream/devel

- Push your development to your forked GitHub repository 

        $ git push origin devel
        Counting objects: 22, done.
        Delta compression using up to 8 threads.
        Compressing objects: 100% (6/6), done.
        Writing objects: 100% (6/6), 503 bytes | 0 bytes/s, done.
        Total 6 (delta 5), reused 0 (delta 0)
        To git@github.com:johndoe/specfem3d.git
           4ba0960..f618395  devel -> devel

# Submit new contributions upstream (geodynamics)

## Make a pull request from your forked GitHub repository page

-   Go to your forked repository
-   Click "Pull Request"
-   Click "New Pull Request"
-   Create a pull-request to push the changes from johndoe:devel into geodynamics:devel
    Note that you are not pushing the johndoe:devel branch into the
    geodynamics/devel branch but into **geodynamics:devel**. 
-   Check that the message says "Able to merge - These branches can
    be automatically merged"
-   Click "Click to create pull request for this comparison".

## Await decision from the code maintainers 

Current SPECFEM3D code maintainers are: Matthieu, Dimitri, Daniel and David.

# Keeping your repository in sync

Unless you are using feature branches (which are not described here), you should
probably wait until your changes are merged before updating your local repository.
This will avoid generating unnecessary merges or alternate commits. If you are
familiar with git, you likely already know how to work around these limits.

Updating your local repository is a three stage process:

  - Fetch new commits from upstream (the geodynamics repository):

        $ git fetch upstream
        remote: Counting objects: 91, done.
        remote: Compressing objects: 100% (75/75), done.
        remote: Total 91 (delta 48), reused 34 (delta 16)
        Unpacking objects: 100% (91/91), done.
        From https://github.com/geodynamics/specfem3d
           f36f97e..b87b2a2  devel      -> upstream/devel
        Fetching submodule EXAMPLES
        remote: Counting objects: 152, done.
        remote: Compressing objects: 100% (85/85), done.
        remote: Total 85 (delta 73), reused 0 (delta 0)
        Unpacking objects: 100% (85/85), done.
        From git://vcs.geodynamics.org/specfem3d_examples
           a87764f..bf38c5d  master     -> origin/master

    You may not see any updates to the submodules if they have not been changed.
    (The above sample shows an update to the examples.)

  - Fast-forward merge your repository branch with the upstream branch:

        $ git checkout devel # Not necessary if you're already on devel.
        $ git merge --ff-only upstream/devel
        Updating f36f97e..b87b2a2
        Fast-forward
         DATA/Par_file                                    |    6 +-
         EXAMPLES                                         |    2 +-
         2 files changed, 6 insertions(+), 2 deletions(-)
        $ git submodule update # Only necessary if submodules have changed
        Submodule path 'EXAMPLES': checked out 'bf38c5d4415ed828f173d493adafc1f07c31e7c2'

    You can also apply the above steps to the `master` branch if you wish. As the
    `master` branch is updated very slowly, it is unlikely you will need to do so
    very often.

    If `git` throws an error about being unable to fast-forward merge, then you
    went against recommendations here and made additional changes. There are two
    possibilities:

      - You modified a few files, but did not commit them. You can use the command
        `git stash` to temporarily store your changes, then `git stash pop` at the
        end of these instructions to restore the changes.
      - You modified files _and_ made additional commits. Removing the `--ff-only`
        flag will allow the merge to proceed, but you may need to resolve conflicts
        and you will be creating a merge commit. Be sure that is your intended result.

  - Push your local changes to your fork on GitHub:

        $ git push origin devel
        Counting objects: 230, done.
        Delta compression using up to 4 threads.
        Compressing objects: 100% (151/151), done.
        Writing objects: 100% (162/162), 77.73 KiB | 0 bytes/s, done.
        Total 162 (delta 120), reused 22 (delta 11)
        To git@github.com:johndoe/specfem3d.git
           3d0000c..b87b2a2  devel -> devel

    This step is not strictly necessary. You are free to wait until you have made additional
    changes before pushing to GitHub.

# Useful Aliases

Some developers find it very useful to define aliases once and for all in their .bash_profile or .cshrc file for the most useful sets of Git commands to type, and then use them all the time instead of the numerous Git commands above. Here are examples for a .cshrc file:

To get a copy of the "devel" branch of the code once and for all (replace "komatits" with your login at GitHub):

alias getinitialcopyofthecode 'git clone --recursive https://github.com/komatits/specfem3d.git SPECFEM3D ; cd SPECFEM3D/ ; git remote add upstream https://github.com/geodynamics/specfem3d.git ; git fetch upstream ; git remote set-url origin https://komatits@github.com/komatits/specfem3d.git ; git checkout --track origin/devel ; cd examples ; git checkout master ; git remote set-url --push origin ssh://git@vcs.geodynamics.org/specfem3d_examples ; cd .. ; git branch '

To commit all your modified files:

alias gitcommit "git commit -a"

To push all your local (committed) changes to your GitHub fork and then merge them to the official Git version of SPECFEM using a pull request (this does NOT apply to the "examples" directory because it is not stored at GitHub, see below):

alias gitpush "git push origin devel ; echo 'now go to the GitHub web site to do a pull request'"

To push all your local (committed) changes to the examples:

alias gitpushexamples "git push origin master"

To keep your local version of the code up-to-date:

alias gitupdate "git fetch upstream ; git checkout devel ; git merge --ff-only upstream/devel ; git submodule update ; git push origin devel"

And then, to work on the code, all you will ever have to do is type:

getinitialcopyofthecode     (once and for all, to get the initial copy of the code after a creating a "Fork" on your GitHub web page)

and then, in everyday work:

gitupdate

gitcommit

gitpush

# Modifying the Examples

It is OK to keep a single copy of the EXAMPLES even if we have a "devel" and a "master" branch
for the source code because
the parent repo records the commit id of the submodule
to use. When you clone master, you get the commit for EXAMPLES that
master wants (without the new parameter in Par_file). When you clone
devel, you get the commit for EXAMPLES that devel wants (with the new
parameter). 

The EXAMPLES are maintained on a different repo at CIG.
To modify them, there are a couple extra steps you need to do because the EXAMPLES are in a submodule. An important thing to note is that submodules are completely independent repositories. From the outer repository, the submodule just appears "dirty" if you've made changes to it. From the submodule, the outer repository may as well not exist. This independence is important, though, because it ensures that everything is in the state you expect when you clone. This independence has some consequences, though:

Firstly, you do not get a branch when you clone recursively. Instead you get the commit that the parent repository says you should get. So if you want to update master of the submodule, you need to explicitly check out master.

Second, to commit to the submodule, you need to be in that directory.

Third, after committing to the submodule, you need to update the outer repository as well.

That explanation might be a bit confusing, so I'll try to explain it in commands:

    git clone --recursive ...

    cd EXAMPLES/

    # By default, we will have commit <123456> because the outer repository said that's what it wants.
    # Instead, we checkout master here, because we want to update the branch for everyone.
    git checkout master

    # You need to change the push URL to use your authenticated SSH key.
    # Send Eric your public key to gain access.
    git remote set-url --push origin ssh://git@vcs.geodynamics.org/specfem3d_examples

    # Edit something
    vim something...

    # Commit
    git commit -a

    # Put the updated examples are on the CIG servers.
    git push origin master

    # Now the central EXAMPLES repository has our changes, but the outer repository (SPECFEM2D or
    # SPECFEM3D) does not know about them.
    cd ..

    # Record the new commit that should be used with the outer repo:
    git add EXAMPLES

    # Commit
    git commit -m "Updates EXAMPLES with new example <xyz>"

    # Send update to GitHub
    git push origin devel

One last question you might have is, why am I pushing to the master branch on EXAMPLES? Wouldn't that change the master branch of SPECFEM3D/SPECFEM2D?

The answer is no, because the two repositories are independent. In the master branch of SPECFEM3D, it says "I want commit 123", but in the devel branch, it might say "I want commit 456".

# Suggestions for SPECFEM programmers

When programming new features or routines for SPECFEM3D or SPECFEM3D_GLOBE, if you need to use MPI, please do not call MPI directly but rather use the wrapper routines that you will find in file src/shared/parallel.f90.

# Suggestions for future Wiki changes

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

