This repository contains Ethan's dotfiles on MacBook Pro and TACC HPC systems.

# Installation

Installation instructions are based of of [this](https://www.atlassian.com/git/tutorials/dotfiles) Atlassian guide.

1. Create the `config` alias:

```bash
alias config='/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME'
```

2. **(Optional)**: Add the bare repo to your `.gitignore` if `$HOME` is already in a repo:

```bash
echo ".cfg" >> .gitignore
```

3. Clone this repo

```bash
git clone --bare https://github.com/ethan-n-ho/dotfiles.git $HOME/.cfg
```

4. Checkout the repository branch. Git might complain about unsaved changes; commit these files to a new branch or save to a backup folder.

```bash
config checkout
```

5. Hide untracked files

```bash
config config --local status.showUntrackedFiles no
```