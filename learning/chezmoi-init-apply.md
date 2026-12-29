# chezmoi: init vs apply

chezmoi keeps your dotfiles in one folder (the source) and copies them into your
home folder.

```
SOURCE FOLDER                          CHEZMOI'S OWN FILES
~/.local/share/chezmoi/ (default)      ~/.config/chezmoi/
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
- builds `chezmoi.yaml` from the template
- the template can read your own answers (example: a `flags.yaml` file)
- copies no dotfiles

**`chezmoi apply`**
- copies the dotfiles into the home folder
- saves a fingerprint of each file in the notebook

`chezmoi init --apply` runs both.

```
changed a dotfile in the source?            run  chezmoi apply
changed the template or what it reads?      run  chezmoi init
```

## Fingerprint

```
apply writes .zprofile   notebook saves its fingerprint (7625…)
you edit .zprofile       fingerprint on disk now differs
next apply               disk ≠ notebook, so chezmoi asks before overwriting
```

## Try it

These only look, they change nothing.

```sh
chezmoi source-path   # where the source folder is
chezmoi managed       # which files chezmoi looks after
chezmoi diff          # what apply would change
```
