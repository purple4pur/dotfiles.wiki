> Tested on Ubuntu 20.04 LTS

## Install scoop

```bash
sudo snap install chezmoi --classic
```

## Use dotfiles

```bash
chezmoi init --apply https://github.com/purple4pur/dotfiles.git # First-time initialization
chezmoi update                                                  # Pull latest changes
```

## Install Starship and zoxide

```bash
sudo snap install starship zoxide
```

If failed, zoxide can be installed by:

```bash
# this will install only for current user
curl -sS https://webinstall.dev/zoxide | bash
```

## Setup Shell config

Append this to `~/.bashrc` :

```bash
source ~/.config/.bash_setup
```