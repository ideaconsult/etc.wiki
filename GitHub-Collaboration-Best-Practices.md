## Introduction
This document attempts to standardize the collaboration procedures when contributing to IDEAconsult's repositories on GitHub. The main goal is to ensure efficiency and consistency in the work process and the overall quality of the final product.

The key words "**MUST**", "**MUST NOT**", "**REQUIRED**", "**SHALL**", "**SHALL NOT**", "**SHOULD**", "**SHOULD NOT**", "**RECOMMENDED**",  "**MAY**", and "**OPTIONAL**" in this document are to be interpreted as described in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## TL;DR
* Use [pull requests](https://help.github.com/articles/about-pull-requests/) whenever possible. Direct commits to `master` are acceptable only for trivial changes.
* Use separate branches for each enhancement or fix you're working on, unless the circumstances dictate otherwise.
* Give the branches appropriate names, e.g. `fix/238` (where _238_ is the issue number) or `ehn/my-awesome-feature`.
* **DO NOT** merge new commits from `master` to your branches: either [rebase](http://git-scm.com/docs/git-rebase) your branches to `master` or wait till the final [merge](http://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) into `master`.

## Short step-by-step
1. [Fork](https://help.github.com/articles/fork-a-repo/) the repo you want to contribute to into your account.
1. `git clone https://github.com/youraccount/forkedrepo` (_q.v._ [git clone](http://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository#Cloning-an-Existing-Repository))
1. `git remote add upstream https://github.com/ideaconsult/forkedrepo` (optional, see _Rebase_ below, _q.v._ [git remote](http://git-scm.com/docs/git-remote))
1. `git checkout -b enh/coolfeature` (_q.v._ [git checkout](http://git-scm.com/docs/git-checkout), [git branch](http://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging), [in GitHub](https://help.github.com/articles/creating-and-deleting-branches-within-your-repository/))
1. Make your commits.
1. Rebase (optional, but highly desirable unless circumstances dictate to use _merge_):
   1. `git fetch upstream master`
   1. `git rebase -i upstream/master`
   1. Use the appropriate commands for each of your commits. In particular, you may want to `squash/fixup` commits that had only been intermediate stages. Remember that `rebase` rewrites the branch history! (_q.v._ [git rebase](http://git-scm.com/book/en/v2/Git-Branching-Rebasing), [squash _et al._](http://git-scm.com/book/en/v2/Git-Tools-Rewriting-History))
   1. `git push -u origin enh/coolfeature` (note that you MUST push to **your** forked repo, not to the original one you forked from; _q.v._ [git push](http://git-scm.com/docs/git-push), [git remote](http://git-scm.com/docs/git-remote))
   1. Create a [pull request](https://help.github.com/articles/about-pull-requests/) for the original repo from your newly pushed branch.
   1. If necessary, continue pushing commits to that branch, while rebasing if master is updated, until the pull request is accepted.

## Advanced topics
### Keeping your fork up-to-date
_For more detailed information, see [Syncing a fork](https://help.github.com/articles/syncing-a-fork/)._

1. `git fetch upstream`
1. `git checkout master` (or whatever branch you want to sync)
1. `git merge upstream/master` (remember that in general you MUST keep your own commits in separate branches!)
1. `git push origin master` (remember that _origin_ is the remote name of **your** fork; see `git remote -v`)