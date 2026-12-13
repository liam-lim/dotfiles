# chezmoi: where each piece lives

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

Notebook = a fingerprint of every file chezmoi last wrote.

## init vs apply

```
chezmoi init     renders .chezmoi.yaml.tmpl  ──▶  chezmoi.yaml
chezmoi apply    copies source files         ──▶  home folder
```

```
changed a dotfile in the repo?               run  chezmoi apply
changed .chezmoi.yaml.tmpl or flags.yaml?    run  chezmoi init
```

`chezmoi init --apply` runs both.

## setup-machine

```
ask_flags      ──▶  ~/.config/machine/flags.yaml
clone_repo     ──▶  ~/.local/share/chezmoi/
run_ansible    ──▶  installs chezmoi
run_chezmoi    ──▶  chezmoi init --apply
                      1. init:   flags.yaml + template ──▶ chezmoi.yaml
                      2. apply:  source files ──▶ home folder
```

The repo goes in `~/.local/share/chezmoi` because chezmoi looks there by
default.

## apply and an existing file

```
file on disk              chezmoi's notebook          result
─────────────────────     ────────────────────────    ──────────────────
missing                   -                           written
changed by you            "I wrote A"                 asks: diff / overwrite / skip / quit
already there             (nothing)                   overwritten
```
