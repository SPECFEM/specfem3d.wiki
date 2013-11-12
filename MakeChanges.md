**Table of Contents**

- [Make the changes](MakeChanges#make-the-changes)
	- [Create a feature branch](MakeChanges#create-a-feature-branch)
	- [Modify the code](MakeChanges#modify-the-code)
	- [Commit locally](MakeChanges#commit-locally)
	- [Merge](MakeChanges#merge)
	- [Delete the feature branch](MakeChanges#delete-the-feature-branch)
	- [Check that our local devel branch is up to date](MakeChanges#check-that-our-local-devel-branch-is-up-to-date)
	- [Push](MakeChanges#push)
	- [Pull-request](MakeChanges#pull-request)

# Make the changes
## Create a feature branch
Create a *feature24* branch from *devel* branch to work on a the feature \#24.
```
$ git branch
* devel 
  master
$ git checkout -b feature24
Switched to a new branch 'feature24'
```

##  Modify the code

```
$ vim hello.c
$ git add hello.c
```

## Commit locally

```
$ git commit -m "Change to hello.c"
```

## Merge 
Merge our feature branch into the *devel* branch

```
$ git checkout devel
$ git merge feature24
Updating 0da8bc3..70cf2c6
Fast-forward
hello.c | 3 +--
1 file changed, 1 insertion(+), 2 deletions(-)
```

## Delete the feature branch

```
$ git branch -d feature24
Deleted branch feature24 (was 70cf2c6).
```

## Check that our local devel branch is up to date
Check that your local *devel* branch is in sync with upstream/devel. If someone committed some changes while you were developing, you need to pull these changes. This decrease the risks of conflict during the pull-request

-   git fetch upstream: git fetch will already tell you if something as
    changed:

```
$ git fetch upstream
remote: Counting objects: 5, done.
remote: Compressing objects: 100% (1/1), done.
remote: Total 3 (delta 2), reused 3 (delta 2)
Unpacking objects: 100% (3/3), done.
From github.com:PrincetonUniversity/HelloWorld
   24c8e09..c486ea4  devel      -> upstream/devel
```

-   see what has changed:

```
git diff devel upstream/devel
```

-   to merge:
    -   locally:

```
git merge upstream/devel
```

-   push the changes to origin/devel:

```
git push origin devel
```

## Push
Push the changes to origin/devel

```
git push origin devel
```

## Pull-request
create a pull-request to push the changes from origin/devel into upstream/QA

Note that we are not pushing the origin/devel branch into the
upstream/devel branch but into upstream/QA. This is so that your changes
can be tested by the buildbot before being committed to the devel
branch.

-   Go to the GitHub web site as djlfr, select the repository HelloWorld
    and the branch *devel*. In the top right corner, click on "Pull
    Requests"

![](./figures/GitHubPullRequest.png) 

-   Then click on "New pull request"
![](./figures/GitHubNewPullRequest.png) 
-   On the next page, click "Edit" to edit the branches you included in your pull-request. You need to pull
the changes from djlfr:devel into PrincetonUniversity:QA.
![](./figures/GitHubEditBranchForPullRequest.png) 
- Click "Click to create a pull request for this comparison" Make sure that the next page says "Able to merge" before sending the pull-request. If it says "unable to merge", then there are conflict that you need to solve.
![](./figures/GitHubAbleToMerge.png)
- Then click "Send pull request". An e-mail will be sent to the
maintainers and buildbot will run some tests on your changes. Once
buildbot has blessed your changes, they will be pushed to the central
*devel* branch and eventually to the *master* branch with the next
production release.