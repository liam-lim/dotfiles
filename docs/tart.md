# Tart VM

Create and start a fresh VM:

```sh
tart clone ghcr.io/cirruslabs/macos-golden-gate-vanilla:latest <vm>
tart run <vm>
```

SSH from the host into a VM (password `admin`):

```sh
ssh admin@$(tart ip <vm>)
```

If `tart ip` finds no IP, try `tart ip <vm> --resolver arp`.

Test a branch before merging:

```sh
bash <(curl -fsSL https://raw.githubusercontent.com/liam-lim/dotfiles/<branch>/setup-machine) -b <branch>
```

The VM's sudo needs no password, so at `BECOME password:` any answer works.

Clean up:

```sh
tart list
tart stop <vm>
tart delete <vm>
```
