# Git shorthand commands

-   `git-autosquash`: Autosquash all commits on this branch, applying fixups.
-   `git-feat`: Checkout a new feature branch from main
-   `git-fix`: Start a new fix branch
-   `git-fixup`: Select a commit on this branch, then create a fixup commit for it.
-   `git-git`: Treat "git git" as "git"
-   `git-pick`: Cherry-pick a commit from a branch:
-   `git-root`: Cd to the root of the current git repository
-   `git-s`: Switch branches by fuzzy matching
-   `git-see`: Run git show on the selected commit on this branch
-   `git-start`: Checkout a new branch from main
-   `git-unstash`: Pick git stash to pop with fuzzy matching

Some of these commands depend on [fzf](https://github.com/junegunn/fzf).

The base branch is `main` by default, but can be overridden by setting the `BASE_BRANCH` environment variable.

To install these commands, clone this repository, then add it to path.
