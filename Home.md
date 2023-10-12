https://www.bowmanjd.com/dotfiles/dotfiles-2-bare-repo/

# [Define GIT Bare Repository](https://github.com/raven2cz/dotfiles/#define-git-bare-repository)
This dotfiles project is defined as git bare repository. You can ensure your dotfiles by similar way. See the usage concept. In this case, the git bare repository is cloned to the $HOME/.dotfiles and the existing files which are already included in the bare are moved to the $HOME/.config-backup directory. After this, all config files are checked out to the correct places in your $HOME directory and synced with this repo.

```bash
#!/bin/bash
git clone --bare git@github.com:raven2cz/dotfiles.git $HOME/.dotfiles
function config {
   /usr/bin/git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME $@
}
config checkout --force
config config status.showUntrackedFiles no
```

For your shell, you can use alias. Basic usage:

```bash
alias config='/usr/bin/git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME'
config config --local status.showUntrackedFiles no

config status
config add .xinitrc
config commit -m "Add xinitrc"
config add .bashrc
config commit -m "Add bashrc"
# change more already commited files, add all updated, do NOT use --all
config add -u
config commit -m "details"
config push
```

## Submodules

To add dependencies, you can use git submodules like this:

```shell
config submodule add https://github.com/zsh-users/zsh-syntax-highlighting .config/zsh/plugins/zsh-syntax
-highlighting
```