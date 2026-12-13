# Flags

Flags are asked once per machine in `setup-machine` and saved in `~/.config/machine/flags.yaml`:

```yaml
provider: tart
profile: personal
```

chezmoi (`home/.chezmoi.yaml.tmpl`) and Ansible (`ansible/site.yml`) both read
that file. They never talk to each other.

```
┌─ physical host (invisible to chezmoi) ───────────────────────┐
│                                                              │
│  ┌─ provider: tart | incus | orbstack | cloud | bare ─────┐  │
│  │                                                        │  │
│  │  ┌─ OS: darwin | linux | windows (chezmoi.os) ──────┐  │  │
│  │  │                                                  │  │  │
│  │  │  ┌─ profile: personal | employer | client ────┐  │  │  │
│  │  │  │                                            │  │  │  │
│  │  │  └────────────────────────────────────────────┘  │  │  │
│  │  │                                                  │  │  │
│  │  └──────────────────────────────────────────────────┘  │  │
│  │                                                        │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

| Flag | Meaning | Examples |
|---|---|---|
| `provider` | What runs this OS | tart, incus, orbstack, cloud, bare |
| `chezmoi.os` | Which OS, chezmoi built-in | darwin, windows, linux |
| `profile` | Who I work for on this node | personal, an employer, a client |
