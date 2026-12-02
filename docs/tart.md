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
sh -c "$(curl -fsLS get.chezmoi.io)" -- -b "$HOME/.local/bin" init --apply --use-builtin-git true --branch <branch> liam-lim
```

Clean up:

```sh
tart list
tart stop <vm>
tart delete <vm>
```
