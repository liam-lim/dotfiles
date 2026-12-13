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

## The two commands

**`chezmoi init`**
- renders the config template into `~/.config/chezmoi/`
- fills it with the answers in `~/.config/machine/flags.yaml`
- copies no dotfiles

**`chezmoi apply`**
- copies the dotfiles into the home folder
- saves a fingerprint of each file in the notebook

`chezmoi init --apply` runs both.

```
changed a dotfile in the repo?               run  chezmoi apply
changed .chezmoi.yaml.tmpl or flags.yaml?    run  chezmoi init
```

## Fingerprint

A short code made from a file's contents. Any edit changes it, so chezmoi can
tell when you changed a file yourself.

```
apply writes .zprofile   notebook saves its fingerprint (7625…)
you edit .zprofile       fingerprint on disk now differs
next apply               disk ≠ notebook, so chezmoi asks before overwriting
```
