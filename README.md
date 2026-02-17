# My linux configs

Personal configuration files I use to set up my shell and terminal environment on new machines.

## What's included

- `zshrc` – Zsh shell configuration (aliases, prompts, quality-of-life tweaks).
- `tmux.conf` – Tmux configuration (keybindings, status line, sane defaults).

## Usage

Clone this repo into a convenient location, then link the files you want into your home directory.

```bash
git clone git@github.com:darkLord19/configs.git ~/.configs
cd ~/.configs

# Example: link configs into place
ln -sf "$PWD/zshrc" ~/.zshrc
ln -sf "$PWD/tmux.conf" ~/.tmux.conf
```

Restart your shell (and tmux, if running) to pick up the changes.

## License

See `LICENSE` for licensing details.
