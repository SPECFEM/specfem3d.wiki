Table of Contents
-----------------

-   [1. One time configurations for all repos](Using-Git-for-SPECFEM-through-Hub#one-time-configurations-for-all-repos)
    -   [1.1. Configure ssh-keys for GitHub](Using-Git-for-SPECFEM-through-Hub#configure-ssh-keys-for-github)
    -   [1.2. Install hub](Using-Git-for-SPECFEM-through-Hub#install-hub)
    -   [1.3. Download our configuration script config\_repo](Using-Git-for-SPECFEM-through-Hub#download-our-configuration-script-config_repo)

-   [2. One-time configuration for each repo](Using-Git-for-SPECFEM-through-Hub#one-time-configuration-for-each-repo)
-   [3. Regular daily usage](Using-Git-for-SPECFEM-through-Hub#regular-daily-usage)

One time configurations for all repos
===============================================================================

Configure ssh-keys for GitHub
-----------------------------------------

-   [https://help.github.com/articles/generating-ssh-keys](https://help.github.com/articles/generating-ssh-keys)

If you already have SSH keys on your machine, in the Web page above you can ignore the first part and simply upload your existing key to GitHub.

Install hub
-------------------------
- Install the package called `ruby` using your package manager or any other suitable method (for instance on Linux machines you can type `sudo apt-get install ruby` or `sudo yum install ruby` or similar)

- Download the package called `hub`:

        $ git clone https://github.com/github/hub.git

- Install `hub` somewhere in your `PATH` e.g. `~/bin`

        $ mkdir -p ~/bin
        $ cd hub
        $ rake install prefix=~/bin
        $ cd ~/bin
        $ ln -s bin/hub

- Permanently alias `git` to `hub`. Put it in your `.bashrc`. Make sure the path where you have installed `hub` is executable and is in your `PATH`.

        $ alias git='hub'

Download our configuration script `config_repo`
------------------------------------------------------------------------------------------------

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
=============================================================================

- Clone the repo on your machine

        $ git clone geodynamics/specfem3d

- Checkout the `devel` branch

        $ cd specfem3d
        $ git checkout -b devel origin/devel
- Call our configure

        $ config_repo your_github_name

- create a fork (a copy of the repo on your GitHub account)

        $ git fork

Regular daily usage
===============================

- update your copy of the repo

        $ git pull

- make some changes to any file you want using your favorite editor (in the line below we use `vi` as an example)

        $ vi some_file.f90

- commit your changes locally, adding a very short message (one line) explaining what you have changed

        $ git commit -a -m "Explain your commit"

- push your changes to your GitHub fork

        $ git push

- Create a pull-request to get your changes into the main repo

        $ git pull-request

Note (optional): It is not strictly necessary to create a pull request for _every_ commit you make if you do not want to, you can safely submit pull requests after making a few commits instead if you prefer.