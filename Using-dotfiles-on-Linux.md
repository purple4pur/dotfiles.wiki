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