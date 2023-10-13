# Using a bare git repository

Some inspiration (more than that...): 
- https://www.bowmanjd.com/dotfiles/dotfiles-2-bare-repo/
- https://github.com/raven2cz/dotfiles/#define-git-bare-repository

And for a quick copy paste:

```shell
export DOTFILES="$HOME/.dotfiles"
export DTF_REPO="https://github.com/wookiesh/dotfiles.git"

dtf () {
  git --git-dir="$DOTFILES" --work-tree="$HOME" "$@"
}

dtfnew () {
  git clone --bare $1 $DOTFILES
  dtf config --local status.showUntrackedFiles no
  dtf switch -c base

  echo "Please add and commit additional files"
  echo "using 'dtf add' and 'dtf commit', then run"
  echo "dtf push -u origin base"
}

dtfupdate () {
  dtf pull --recurse-submodules
}

dtfrestore () {
  git clone --bare --depth 1 --recurse-submodules --shallow-submodules $1 $DOTFILES
  dtf config --local status.showUntrackedFiles no
  dtf checkout -f || echo -e 'Deal with conflicting files, then run (possibly with -f flag if you are OK with overwriting)\ndtf checkout'
  dtf submodule update --init 
}

dtfrestore $DTF_REPO
chsh --shell $(which zsh)
```