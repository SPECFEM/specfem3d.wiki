&nbsp;

### Table of Contents

[Git Workflow and Branches](Git-Workflow#git-workflow-and-branches)  
&nbsp; &nbsp; [Workflow](Git-Workflow#workflow)  
&nbsp; &nbsp; [Branches](Git-Workflow#branches)  
&nbsp; &nbsp; &nbsp; &nbsp; [Branches of the Central Repository](Git-Workflow#branches-of-the-central-repository)  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;[Main Branches](Git-Workflow#main-branches)  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;[Supporting Branch](Git-Workflow#supporting-branch)  
&nbsp; &nbsp; &nbsp; &nbsp; [Branches of the Developers Repositories](Git-Workflow#branches-of-the-developers-repositories)  
[Communication: Letting Others Know What You Are Doing](Git-Workflow#communication-letting-others-know-what-you-are-doing)  
&nbsp; &nbsp; [Development Tracking: Issue Fixing and Feature Development](Git-Workflow#development-tracking-issue-fixing-and-feature-development)  
&nbsp; &nbsp; [Wiki: The Developer Manual](Git-Workflow#wiki-the-developer-manual)  

# Git Workflow and Branches
[[figures/GitRepoBranches.png]]
<div align="center">
<a name="Figure1"> Figure 1: Git repositories and branches</a>
</div>

## Workflow
The git workflow we are proposing is illustrated in  <a href="#Figure1"> Figure 1</a>. It is an [Integration-Manager](http://git-scm.com/book/en/Distributed-Git-Distributed-Workflows#Integration-Manager-Workflow) workflow: there is a  central repository that each developer, or team of developers,  [fork](https://help.github.com/articles/fork-a-repo) to create their own local repository.

The commits to the central repository are controlled by a group of code maintainers. The developers commit their contributions to the central repository through [pull-requests](https://help.github.com/articles/using-pull-requests#fork--pull). Developers may also pull changes from other peers to form subteams. To summarize, the permissions on the central repository are:

* maintainers: push-pull,
* developers: pull only.

This is also referred to as the [Fork & Pull Model](https://help.github.com/articles/using-pull-requests#fork--pull). This is an adaptation of the gitflow model which is based on the [original article by Vincent Driessen](http://nvie.com/posts/a-successful-git-branching-model/)  and used for instance in the [petsc](https://bitbucket.org/jkyle/git-flow-tutorial) project.

## Branches
There are two type of branches, classified by where they live:

1. Branches of the central repository,
2. Branches of the developers repository.

### Branches of the Central Repository

#### Main Branches

The main branches have an infinite lifetime.

* *master*:
	* This is the production code.
	* Each commit to the master is a production release by definition. It will be tagged appropriately (e.g. 1.0, 1.1, 2.0).
	* It has an infinite lifetime.
* *develop*:
	* Contains the latest delivered changes for the next release.
	* Has some level of stability since it passed the buildbot tests.
* *QA* (Quality Assurance):
  * This branch is watched by the buildbot.
  * This is where the contribution of the developers are pulled by the code maintainers.
  * This is a way to make sure that when you pull the develop branch, you are always pulling a tested commit.

#### Supporting Branch

There is one supporting branch in the central repository, called the *maint* (maintenance) branch, it has a finite lifetime. This branch is called *hot fixes* in [Driessen's article](http://nvie.com/posts/a-successful-git-branching-model/) :

* It supports bug fixes against the latest release (i.e. from the master).
* It allows us to fixe bugs without disturbing the development and production processes.


### Branches of the Developers Repositories

The developers create branches for two reasons: to fix an issue or to develop a new feature. The lifetime of these branches is limited to the lifetime of the fix or the development.

The typical life of a topic branch is:

1. creation: a topic branch is created with fork from the **develop** branch from the central repository.
2. usage:
   * the developer commits changes locally.
   * the developer frequently pulls latest changes from the develop branch in the central repository to ensure a smooth final merging.
   * the developer merges his/her development through a pull-request to **QA branch** of central repository.
3. deletion: once the topic is closed, the branch should be deleted.

# Communication: Letting Others Know What You Are Doing
## Development Tracking:  Issue Fixing and Feature Development
The [issue tracker](https://github.com/features/projects/issues) in the GitHub interface lets us track the issues being fixed and  enhancements being made by assigning different labels to issues. We will reserve the label:

* *enhancement* for feature development.
* *bug* for issue fixing.

## Wiki: The Developer Manual
We intend to use the Wiki in the GitHub interface as a developer manual. The Wiki is on the central repository. Anyone with pull access to the central repository is allowed to make changes to the Wiki. Note that the Wiki is itself a git repository that you can clone locally, modify with your favorite Markdown editor and push your changes to the remote server. 