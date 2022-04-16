
## Overview

Branching can easily get out of hand if not carefully managed. That’s why the branching strategy exist. This page explains the following:

-   When should you branch off
-   From which branch you should branch off
-   When you should merge back
-   And to which branch should you merge back to

1.  `git`  is the standard for version control systems
2.  Branches:

-   Feature
-   Develop
-   Master - should always be pristine (never merge into master)
-   Hotfix
- 
## `develop`  branch

Develop branch serves as an integration branch for features. The branch is a protected. It can only be merged to from a pull request.

## `feature`  Branch

All features / new functions / major refactoring are done on feature branches, which are branched from and are merged back into the  `develop`  branch.

To create a feature branch locally, create a new branch from the origin  `develop`  branch:

    git checkout -b feature/branchName origin/develop.

To commit changes, one option is to do it from the command line:

    git commit -am "Your message"

To push this branch to the server

    git push origin feature/branchName

To merge a feature branch into  `develop`, raise a pull request within Github. Once all the status checks have passed you can merge this branch through the Github UI.

Status checks include:

-   A minimum of two people to review the pull request.
-   The testing pipeline passes if any

## `master`  branch

The master branch is a reflection of the codebase that is in, or about to be put into, production. Commits from  `develop`  or from a  `hotfix`  branch are allowed to be merged into  `master`.  `master`  is a protected branch and goes through the same status checks as  `develop`.

## `hotfix`

During testing for a release on staging or if a production incident arises a hotfix is required to be deployed.

To create a hotfix:

-   Create a hotfix branch from master
-   Create a fix in the hotfix branch
-   Raise a PR between the hotfix branch and the  `master`  branch
-   Raise a PR between the hotfix branch and the  `develop`  branch
## Release

For a standard release, the  `develop`  branch is merged into master then master is deployed.

For a hotfix, the master branch will be deployed once the hotfixes have been merged into  `master`. A tag of  `master`  is created after any deployment to production using the pom version number.

**Edge case**

During a hotfix for production, if master is not a reflection of production, create a branch from the latest tag and deploy this branch to production and tag this branch. A review of will be needed before merging the new tagged branch into  `master`.

If  `master`  is not a reflection of production during a standard release, this needs to be resolved before merging develop into master.

## Branch Merge Flow

The branch merge flow direction is one way unless there is a hotfix:

```
Feature -> Develop -> Master

Hotfix -> Master

Hotfix -> Develop
```


