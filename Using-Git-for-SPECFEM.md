**Table of Contents**

- [One time configurations for all repos](#one-time-configurations-for-all-repos)
  - [Open a free account at GitHub](#open-a-free-account-at-github)
  - [Configure ssh-keys for GitHub](#configure-ssh-keys-for-github)
  - [Install hub](#install-hub)
  - [Download our configuration script `config_repo`](#download-our-configuration-script-config_repo)
- [One-time configuration for each repo](#one-time-configuration-for-each-repo)
- [Regular daily usage](#regular-daily-usage)


One time configurations for all repos
=====================================

Open a free account at GitHub
-----------------------------

-   If you do not already have one, you will need to open a free account at <https://github.com>. In order to become a contributor / developer for SPECFEM you do NOT need to create any account on our Web site nor to get access rights from us, the only thing you will need is a GitHub account.

Configure ssh-keys for GitHub
-----------------------------

-   <https://help.github.com/articles/generating-ssh-keys>

Install hub
-----------

-   Install the package called `ruby` using your package manager or any other suitable method (for instance on Linux Ubuntu machines you can type `sudo apt-get install ruby` or `sudo yum install ruby` or similar)

-   Install the package called `rake` using your package manager or any other suitable method (for instance on Linux Ubuntu machines you can type `sudo apt-get install rake` or `sudo yum install rake` or similar)

-   On some Linux systems (for instance Red Hat Linux) you will need to type `sudo yum install rubygem-rake-compiler` or similar instead to install the two above packages

-   Download the package called `hub`:

        $ git clone https://github.com/github/hub.git

-   Install `hub` somewhere in your `PATH` e.g. `~/bin`

        $ mkdir -p ~/bin
        $ cd hub
        $ rake install prefix=~/bin
        $ cd ~/bin
        $ ln -s bin/hub

-   Permanently alias `git` to `hub`. Put it in your `.bashrc`. Make sure the path where you have installed `hub` is executable and is in your `PATH`.

        $ alias git='hub'

Download our configuration script `config_repo`
-----------------------------------------------

-   Copy/paste the following script in `~/bin/config_repo`

        #! /bin/bash
        # Set configuration for github.
        # Configuration is saved in .git/config

        ARGS=1
        if [ $# -ne $ARGS ] || [ $1 == "-help" ]
        then
          echo "usage: config_repo your_github_user_name "
          exit 0;
        fi

        GITHUB_USER=$1

        GITVERSION=`git --version | head -1 | cut -f 3 -d " " | cut -c 3`
        if [ "$GITVERSION" -le 7 ] ; then
          echo "git version >= 1.8 is needed for the scripts to work, but you have"
          git --version
          echo "please install git version >= 1.8 and try again"
          exit -1
        fi

        git config --global url."https://".insteadOf git:// 
        git config branch.master.remote origin
        git config branch.master.merge master
        git config branch.master.pushremote $GITHUB_USER
        git config branch.devel.remote origin
        git config branch.devel.merge devel
        git config branch.devel.pushremote $GITHUB_USER
        git config push.default current
        git remote set-head origin devel

-   Make it executable

        $ chmod u+x ~/bin/config_repo

One-time configuration for each repo
====================================

-   Clone the repo on your machine (VERY IMPORTANT: in what follows the example is given for `specfem3d`, but you can replace that with `specfem2d` or `specfem3d_globe` if you want to use any of the other two packages)

        $ git clone geodynamics/specfem3d

-   Checkout the `devel` branch

        $ cd specfem3d
        $ git checkout -b devel origin/devel

-   Call our configure

        $ config_repo your_github_name

-   create a fork (a copy of the repo on your GitHub account)

        $ git fork

Regular daily usage
===================

-   update your copy of the repo

        $ git pull

-   make some changes to any file you want using your favorite editor (in the line below we use `vi` as an example)

        $ vi some_file.f90

-   commit your changes locally, adding a very short message (one line) explaining what you have changed

        $ git commit -a -m "Explain your commit"


-   if you want,  before committing your changes as explained in the line above, you can check the changes that will get committed by typing one of these two commands:

        $ git status -s

        $ git diff

-   push your changes to your GitHub fork

        $ git push

-   Create a pull-request to get your changes into the main repo

        $ git pull-request

Note (optional): It is not strictly necessary to create a pull request for *every* commit you make if you do not want to, you can safely submit pull requests after making a few commits instead if you prefer. However, it also does not hurt to do so.

