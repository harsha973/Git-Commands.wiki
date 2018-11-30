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
* `git checkout master`
* `git pull origin master`
* `git merge test`
* `git push origin master`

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
* `ex : git checkout -b masterLoyalty LoyaltyRepo/master`

