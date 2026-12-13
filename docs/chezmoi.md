# chezmoi: init vs apply

chezmoi copies. Nothing is linked: editing `~/.zshenv` does not change the repo.

```
REPO                                   CHEZMOI'S OWN FILES
~/.local/share/chezmoi/home/           ~/.config/chezmoi/
│                                      │
├── .chezmoi.yaml.tmpl ───(init)─────▶ ├── chezmoi.yaml        settings + data
│                                      └── chezmoistate.boltdb notebook
│
├── dot_zshenv ───────────(apply)──┐
└── dot_config/... ───────(apply)──┤
                                   ▼
                                HOME FOLDER
                                ~/.zshenv
                                ~/.config/...
```

- `init` renders the config template, filled with the answers in `~/.config/machine/flags.yaml`, into `~/.config/chezmoi/`. It copies no dotfiles.
- `apply` copies the dotfiles into the home folder.
- The notebook is a fingerprint of every file chezmoi last wrote.

```
changed a dotfile in the repo?               run  chezmoi apply
changed .chezmoi.yaml.tmpl or flags.yaml?    run  chezmoi init
```

`chezmoi init --apply` runs both.
