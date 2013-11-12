See also [GitHub Help: Fork A Repo.](https://help.github.com/articles/fork-a-repo)

![](./figures/ForkAndLocalRepo.png)

Table of Contents
-----------------

-   [1 Fork PrincetonUniversity/HelloWorld on djlfr GitHub account](setting-up-your-remote-and-local-repositories-to-work-on-your-own-and-collaborate#1-fork-princetonuniversityhelloworld-on-djlfr-github-account)
-   [2 Clone the Fork on your machine](setting-up-your-remote-and-local-repositories-to-work-on-your-own-and-collaborate#2-clone-the-fork-on-your-machine)
-   [3 Configure remotes](setting-up-your-remote-and-local-repositories-to-work-on-your-own-and-collaborate#3-configure-remotes)
-   [4 Add local branches](setting-up-your-remote-and-local-repositories-to-work-on-your-own-and-collaborate#4-add-local-branches)

1 Fork PrincetonUniversity/HelloWorld on djlfr GitHub account
-------------------------------------------------------------

-   Login on GitHub as djlfr.
-   Navigate to the repository PrincetonUniversity/HelloWorld
-   click "Fork" (on the top left corner). When asked "Where should we
    fork this repository?" select your Github account (djlfr here).

![](./figures/GitHubFork.png)

2 Clone the Fork on your machine
--------------------------------

Now you have a copy (the Fork) of the central repository on your GitHub
account. You need to clone it on your local machine.

~~~~ {.example}
git clone git@github.com:djlfr/HelloWorld.git
~~~~

3 Configure remotes
-------------------

At the moment you can only pull changes from your own remote repository
(djlfr/HelloWorld). In order to be able to pull changes from the central
repository (PrincetonUniversity/HelloWorld), into your local clone, you
need to configure PrincetonUniversity/HelloWorld as a remote for your
local repository.

~~~~ {.example}
git remote add upstream git@github.com:PrincetonUniversity/HelloWorld.git
~~~~

Now if you list all the local and remote branches, you get:

~~~~ {.example}
$ git branch -a
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/QA
  remotes/origin/devel
  remotes/origin/master
  remotes/upstream/QA
  remotes/upstream/devel
  remotes/upstream/master
~~~~

This show that you have one local branch (master) and 6 remote branches:
3 for origin (djlfr/HelloWorld) and 3 for upstream
(PrincetonUniversity/HelloWorld).

4 Add local branches
--------------------

You may have noticed that the master branch is the only local branch. To
convince yourself

~~~~ {.example}
$ git branch
* master
~~~~

This is because when you clone a repository, it generally automatically
creates a master branch that tracks origin/master (see [Git Book - Git
Branching - Remote
branching](http://git-scm.com/book/en/Git-Branching-Remote-Branches#Tracking-Branches)).
You need to set up a tracking branch for *devel*:

~~~~ {.example}
git checkout --track origin/devel
~~~~

Now check again

~~~~ {.example}
$ git branch
* devel
  master
~~~~