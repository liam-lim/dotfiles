# setup-machine: why each step

Each step gives the next one what it needs.

```
CLT ──▶ repo ──▶ uv ──▶ Ansible ──▶ chezmoi
```

```
CLT       gives git and build tools (a blank Mac only has shims that open a popup)
repo      git clones the repo, which holds the playbook and the dotfiles
uv        gives Python, and the exact Ansible version from uv.lock
Ansible   installs Homebrew, and Homebrew installs chezmoi
chezmoi   writes the dotfiles into the home folder
```

## Created in the home folder

```
~
├── .config
│   ├── machine/flags.yaml        flags
│   ├── uv/uv-receipt.json        uv
│   └── chezmoi/                  chezmoi
├── .local
│   ├── bin/{uv,uvx}              uv
│   └── share/chezmoi/            repo
├── .cache/uv/                    Ansible
├── .ansible/                     Ansible
└── .zshenv, ...                  chezmoi
```

Outside the home folder: CLT in `/Library/Developer/CommandLineTools`,
Homebrew and chezmoi in `/opt/homebrew`.

## Appendix: why `git` works on a blank Mac, but only opens a popup

`/usr/bin/git` is not git. It is a shim: a small program that finds the real git
and runs it. The same file is also `install_name_tool`, `make` and dozens more.

```
you run:  git clone ...
              │
              ▼
         /usr/bin/git         the shim
              │  asks xcode-select: where is the developer folder?
              ▼
   found:  /Library/Developer/CommandLineTools/usr/bin/git  ──▶ runs the real git
   none:   popup "install the command line tools?"          ──▶ waits for a click
```

`xcode-select` stores that one answer, the developer folder.

```
xcode-select -p                                                 show it
sudo xcode-select --switch /Library/Developer/CommandLineTools  change it
```

`setup-machine` switches it to the CLT folder, so git never comes from an old
Xcode.

To install the CLT without the popup, see `install_clt` in `setup-machine`: a marker file in the temp folder tricks Software Update into offering it.

## Appendix: which Python Ansible uses

```
/usr/bin/python3                                  Apple's, 3.9.6        not used

~/.local/share/uv/python/cpython-3.13-.../        uv's own, 3.13        used
        ▲
        │ symlink
~/.local/share/chezmoi/ansible/.venv/             the venv: Python + ansible-core
├── bin/python ──┘
└── bin/ansible-playbook
```

- **Why not Apple's:** it is old (3.9), and it is another shim into the CLT.
- **Why uv's:** `pyproject.toml` asks for 3.13 or newer and
  `python-preference = "only-managed"`, so uv always uses its own Python, never
  Apple's or Homebrew's.
- **The venv** holds Ansible and its libraries, pinned by `uv.lock`. It lives in
  the repo (`ansible/.venv`) and only links to uv's Python.

Ansible uses Python twice: to run itself, and to run each task on the target.
Here the target is this same machine, and by default Ansible would pick Apple's
Python for it. `inventory.yml` sets `ansible_python_interpreter` to the venv's
Python, so both use the same one.
