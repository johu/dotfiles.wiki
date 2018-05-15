# Prequisites

## Setup 
Fork this repository to customize it to your needs. Then setup the dotfile management like described in [this guide](https://developer.atlassian.com/blog/2016/02/best-way-to-store-dotfiles-git-bare-repo/). Here is a short version of it:

1. Alias in .bashrc or .zshrc (you will need to set the alias for current session or restart your terminal):
```bash
alias config='/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME'
```
2. Prevent recursion problems
```bash 
$ echo ".cfg" >> .gitignore
```
3. Clone your dotfiles repository. If you have conflicting files while `config checkout`, then backup/move them away.
```bash
$ git clone --bare <git-repo-url> $HOME/.cfg
$ config checkout
```
4. Don't show untracked files
```bash
$ config config --local status.showUntrackedFiles no
```

## Workflow
You can use `config` commands to add and update your dotfiles.
```bash
$ config status
$ config add .vimrc
$ config commit -m "Add vimrc"
$ config add .bashrc
$ config commit -m "Add bashrc"
$ config push
```