# dotfiles

Sets up a Mac: [Ansible](https://docs.ansible.com) for everything outside the
home folder, [chezmoi](https://www.chezmoi.io) for the dotfiles inside it.

## Install

On a fresh Mac:

```sh
bash <(curl -fsSL https://raw.githubusercontent.com/liam-lim/dotfiles/main/setup-machine)
```

It asks which machine this is, then installs the Command Line Tools, uv,
Ansible, Homebrew and chezmoi, and writes the dotfiles. It asks your password
once for the Command Line Tools and once for Ansible.

Safe to run again:

```sh
~/.local/share/chezmoi/setup-machine
```
