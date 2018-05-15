# Prequisites

## Dotfile mangement
Short version of this [Guide for dotfile management](https://developer.atlassian.com/blog/2016/02/best-way-to-store-dotfiles-git-bare-repo/).

1. Alias in .bashrc or .zshrc:
```bash
alias config='/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME'
```
2. Prevent recursion problems
```bash 
$ echo ".cfg" >> .gitignore
```
3. Clone your dotfiles repository
```bash
git clone --bare <git-repo-url> $HOME/.cfg
```