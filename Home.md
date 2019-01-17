**Tag & push**
* `git tag -a v1.0.1.23 -m "Version 1.0.1(23)"`
* `git push origin --tags`

**Add(stage) files modified/added to commit**
* `git add .`

**Status**
* `git status`

**Branch - Know which branch you are on**
* `git branch`

**Show all branches including remote ones**
* `git branch -a  `

**Checkout - new branch**
* `git checkout -b <branchname>`

**checkout - existing branch in local**
* `git checkout <branchname>`

**Go to new line after git diff**
* `Ctrl+z`

**Git commit**
* `git commit -m "Message"`

**Git push**
* `git push origin <branch-name>`

**Git merge & Push**
* `git checkout <MergeIntoBranch>` # This branch which you want to merge other branch
* `git pull origin <MergeIntoBranch>` # make sure you have latest changes
* `git merge <BranchToMerge>` # merge branch
* `git push origin <MergeIntoBranch>` # Push merged changed. Well, if there are no conflicts

**Delete a tag**
* `git tag -d tagname`
* `git push origin :refs/tags/tagname`

**Get list of tags**
* `git tag`

**Tag a specific commit**
* `git tag <version> <commitfirsthash>`

**Rename Tag**
* `git tag new_tag_name old_tag_name` # Create alias
* `git tag -d old_tag_name` # Delete tag locally
* `git remote -v` # Check your remote sources:
* `git push origin --tags` # Push  tags
* Ref - http://stackoverflow.com/a/16251698/726625

**Remote repositories**
* `git remote`

**Remote repositories with upstream and downstream**
* `git remote -v`

**Add a remote repo**
* `git remote add <LocalRepoAlias> <RepoURL>`
* `ex: git remote add pb https://github.com/paulboone/ticgit`

**Checkout a new branch from other repo**
* `git fetch`
* `git checkout -b <LocalBranchname> <LocalRepoAlias>/<RemoteBranchname>`
* `ex : git checkout -b masterNZ NZRepo/master`

**Details of the remote repo**
* `git remote show <RepoAliasName>`
* `ex : git remote show NZRepo`

**Configure git user name**
* `git config --global user.name “S P”`

**Configure git email**
* `git config --global user.email “email.id@provider.com”`

**Get config details**
* `git config --list`
* `git config user.name`
* `git config user.email`

**Rename branch on the remote**
* `git branch -m old_branch new_branch` # Rename branch locally
* `git push origin :old_branch` # Delete the old branch
* `git push --set-upstream origin new_branch` # Push the new branch, set local branch

**Delete stash**
* `git stash drop stash@{5}`
* `git stash drop` - If only one in the list

**Ignore Untracked files**
* `git status --porcelain | grep '^??' | cut -c4- >> .gitignore`

**Change commit message of unpushed commits**
* `git commit --amend -m "New Message"` 

**Delete a local branch**
* `git branch -d branch_name`

**Force delete a local branch**
* `git branch -D branch_name`