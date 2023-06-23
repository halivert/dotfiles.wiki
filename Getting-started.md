You should do previous steps to install this dotfiles before clone the repo, first add an alias to add the work tree and the git dir in the same command:

```sh
alias dof="/usr/bin/git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME"
```

Then clone the bare repo in the git dir

```sh
git clone --bare https://github.com/halivert/dotfiles.git $HOME/.dotfiles
dof config remote.origin.fetch +refs/heads/mac:refs/remotes/origin/mac
```

Then checkout and move all the conflicting files

```sh
dof checkout
```

Then install submodules
```sh
dof submodule init
dof submodule update
```

[Original source][1]

---

[1]: https://www.atlassian.com/git/tutorials/dotfiles