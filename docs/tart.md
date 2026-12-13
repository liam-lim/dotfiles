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

Clean up:

```sh
tart list
tart stop <vm>
tart delete <vm>
```
