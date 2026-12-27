# setup-machine: why each step

Each step gives the next one what it needs.

```
CLT ──▶ repo ──▶ uv ──▶ Ansible ──▶ chezmoi
```

```
CLT       gives git (and build tools)
repo      git clones the repo: playbook, uv.lock and dotfiles
uv        reads uv.lock in the repo, then gives Python and the exact Ansible
Ansible   sets up the machine: installs Homebrew, and Homebrew installs chezmoi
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

## Appendix: Command Line Tools

`setup-machine` installs them without Apple's popup, then points `xcode-select` at
them, so git never comes from an old Xcode.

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
