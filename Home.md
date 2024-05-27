# About
This is my personal repository to manage and distribute my dotfiles with just git. Feel free to fork and adjust it to your needs.

## Packages
The listed packages below are used. Please install them with the package manager of your choice beforehand.

* git
* neovim
* zsh
* zsh-autosuggestions
* zsh-syntax-highlighting
* tmux
* colordiff
* bat
* eza
* thefuck
* zoxide
* [oh-my-zsh](https://github.com/robbyrussell/oh-my-zsh)
* [powerlevel10k prompt](https://github.com/romkatv/powerlevel10k)
* alacritty
* fd
* ripgrep
* i3-gaps
* i3lock
* xrandr
* feh
* polybar
* compton
* rofi
* hack
* noto sans
* font awesome
* powerline fonts
* nerd fonts
* Optional: login manager {sddm,gdm,lightdm} (or setup a xinitrc)

## Setup 
Fork this repository to customize it to your needs. Then setup the dotfile management like described in [this guide](https://developer.atlassian.com/blog/2016/02/best-way-to-store-dotfiles-git-bare-repo/). Here is a short version of it:

1. Alias in .bashrc or .zshrc (you will need to set the alias for current session or restart your terminal):
```bash
alias config='/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME'
```
2. Prevent recursion problems
```bash 
$ mkdir -p ~/.config/git
$ echo "~/.cfg" >> .config/git/ignore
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