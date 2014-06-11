Table of Contents
-----------------

-   [1. One time configurations for all repos](Using-Hub#one-time-configurations-for-all-repos)
    -   [1.1. Configure ssh-keys](Using-Hub#configure-ssh-keys)
    -   [1.2. Install hub](Using-Hub#install-hub)
    -   [1.3. Download our configuration script config\_repo](Using-Hub#download-our-configuration-script-config_repo)

-   [2. One-time configuration for each repo](Using-Hub#one-time-configuration-for-each-repo)
-   [3. Regular usage](Using-Hub#regular-usage)

[One time configurations for all repos](Using-Hub#one-time-configurations-for-all-repos)
===============================================================================

[Configure ssh-keys](Using-Hub#configure-ssh-keys)
-----------------------------------------

-   [https://help.github.com/articles/generating-ssh-keys](https://help.github.com/articles/generating-ssh-keys)

[Install hub](Using-Hub#install-hub)
-------------------------
- Install ruby using your package manager or other means.
- Download (clone) the hub repo

        $ git clone https://github.com/github/hub.git

- Put hub somewhere in your PATH e.g. ~/bin

        $ mkdir -p bin
        $ cp hub/bin/hub ~/bin

-   alias git to hub. Put it in your .bashrc.

        $ alias git='hub'

[Download our configuration script config\_repo](Using-Hub#download-our-configuration-script-config_repo)
------------------------------------------------------------------------------------------------

-   Copy/paste the following script in \~/bin/config\_repo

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

[One-time configuration for each repo](Using-Hub#one-time-configuration-for-each-repo)
=============================================================================

- Clone the repo on your machine

        $ git clone geodynamics/specfem3d

- Checkout the devel branch

        $ cd specfem3d
        $ git checkout -b devel origin/devel
- Call our configure

        $ config_repo your_github_name

- create a fork (a copy of the repo on your GitHub account)

        $ git fork

[Regular usage](Using-Hub#regular-usage)
===============================

- update your copy of the repo

        $ git pull

- make some changes 

        $ vim some_file.f90

- commit your changes locally

        $ git commit -a -m "Explain your commit"

- push your changes to your GitHub fork

        $ git push

- Create a pull-request to get your changes into the main repo

        $ git pull-request

Note: It is not necessary to create a pull request for _every_ commit you make. If you are creating a large change and know it will have no chance of compiling, you can save buildbot resources by submitting the pull request after making 2 or 3 commits instead.