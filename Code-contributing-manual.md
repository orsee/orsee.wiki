### Prerequisites

In this document we assume that [[ORSEE repository|https://github.com/orsee/orsee]] has a remote name `origin` in your local repository. The name of your own remote fork of ORSEE could be anything, but we use the term `my_fork` for demonstration purposes.

### Setting up local repository.

Before you will contribute anything, you need to setup local Git repository of ORSEE. First, you need to clone ORSEE repository.
```
git clone git@github.com:orsee/orsee.git
cd orsee
```
This will create a directory with ORSEE code you will be working on. The official ORSEE repository will be the only remote repository tracked in the local clone, and will be called ```origin```. 

Also, you need own ORSEE fork on Github which you will be using for pushing your changes and creating pull requests. Once that is done, navigate to your new repository on Github and copy "clone" url. You need this to setup a new remote repo in your local ORSEE repository:
```
git remote add my_fork git@github.com:<yourusername>/orsee.git
git fetch my_fork
```
The new remote repository you have just added will be called ```my_fork```. If you run ```git remote -v``` command, it should output something similar to this:
```
my_fork git@github.com:<yourusername>/orsee.git (fetch)
my_fork git@github.com:<yourusername>/orsee.git (push)
origin  git@github.com:orsee/orsee.git (fetch)
origin  git@github.com:orsee/orsee.git (push)
```
 
### Procedure to contribute new feature or bugfix to origin/develop 

1. Create new branch with meaningful name, branched from `origin/develop`
    ```
    git checkout -b develop origin/develop
    git checkout –b feature_name
    ```

2. Edit files and make your contribution
3. Commit changes to local branch, provide meaningful description
    ```
    git add *
    git commit
    ```

4. Make sure your branch is still up to date with `origin/develop`, and if needed rebase your branch to the current state of develop
    ```
    git fetch origin
    git rebase origin/develop
    ```

5. Push branch to your Github fork `my_fork/feature_name`
    ```
    git push my_fork feature_name
    ```

6. Issue pull request using Github interface, from head `<yourusername>/orsee`, `feature_name` branch, to base `orsee/orsee`, `develop` branch.

7. Pull request will be discussed and either denied, or accepted. **If you are an admin on orsee/orsee: Never accept your own pull request!**

8. If accepted, `my_fork/feature_name` will be merged into `orsee/develop`. If there is merge conflict because the `origin/develop` has diverted, you will be asked to rebase it and push your `feature_name` branch to `my_fork` again. If change requested, you will need to modify the code, and update `feature_name` branch. 

### Procedure to amend your feature branch and push it for another revision.

### Procedure to publish a new version from develop to master (for maintainer)

1. Update local `master` and `develop`
    ```
    git fetch
    git checkout master
    git rebase origin/master
    checkout develop
    git rebase origin/develop
    ```

2. Apply version bump (housekeeping, increment version number, update CHANGELOG).
    ```
    git checkout develop
    vi config/system.php
    vi config/CHANGELOG
    git add *
    git commit –m “Preparation for release X.Y.Z”
    ```
    Add changelog text to commit message.

3. Push to `origin/develop`
    ```
    git push origin develop
    ```

4. Merge into `master`
    ```
    git checkout master
    git merge origin/develop
    ```
    When merging, amend the merge message to reflect the release version, e.g. "Merge branch 'develop' for Release X.Y.Z".

5. Tag the release version
    ```
    git tag –a orsee_X.Y.Z
    ```
    We need to tag commit, GitHub will be listing it on [[ORSEE repository releases|https://github.com/orsee/orsee/releases]] page.
6. Push master to orsee/orsee master
    ```
    git push origin master
    git push --tags origin master
    ```
7. If necessary, amend the release text using Github interface on [[ORSEE repository releases|https://github.com/orsee/orsee/releases]] page.