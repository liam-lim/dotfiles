# Keep sudo active

sudo forgets your password after about 5 minutes. A long script would stop
halfway and ask again. A small background loop prevents that.

## How it works

```sh
sudo -v                      # ask once
while kill -0 "$$"; do       # while this script exists
  sudo -n -v                 # renew
  sleep 60
done &                       # run in the background
```

```
[200 script] installing...
    └─ [201 loop] "200 exists?" yes → renew, sleep, check again
                                no  → stop
```

```
sudo -v    validate: restart the 5 minutes
sudo -n    non-interactive: if sudo needs the password, show an error instead of "Password:"
sudo -k    kill: end the 5 minutes now
kill -0    signal 0: check if a process exists (it doesn't kill it)
$$         the script's PID
&          run in the background
```

The loop uses `-n` because it runs in the background. A "Password:" prompt from
there would pop up in the middle of the script's own output.

## Why the script benefits from the loop

The script and the loop never talk to each other. They share a record that sudo
keeps on disk, one per user and terminal tab:

```
┌─ tab 1 (ttys001) ─────────┐      ┌─ tab 2 (ttys002) ─┐
│ [100 zsh]                 │      │ [300 zsh]         │
│     └─ [200 script]       │      │                   │
│           └─ [201 loop]   │      │                   │
└─────────────┬─────────────┘      └─────────┬─────────┘
              ▼                              ▼
   you + ttys001: OK at 10:04 🔓    you + ttys002: nothing yet 🔒
```

A tab is not a process. The Terminal app draws it, and a device called a tty
connects it to its programs:

```
[Terminal app]  one process, draws all your tabs
    │
    ├─ tab 1 ── /dev/ttys001 ── [100 zsh] [200 script] [201 loop]
    │
    └─ tab 2 ── /dev/ttys002 ── [300 zsh]
```

The tty works like a pipe between the window and the programs:

```
you type  ──▶  tab 1  ──▶  ttys001  ──▶  [zsh]
you see   ◀──  tab 1  ◀──  ttys001  ◀──  [zsh]
```

A child gets the same tty as its parent, so everything in tab 1 shares one
record. (sudo also saves the PID of the tab's first process, because tty names
get reused.)

The loop uses two ledgers. Both are data, not processes:

```
                where               found by     the loop
process list    kernel memory       PID          reads it: is 200 still there?
sudo's record   file on disk        user + tty   updates it: OK at 10:05
```

See it yourself:

```sh
tty           # this tab's tty
sudo -v       # type your password
sudo -n -v    # no output: remembered
              # now run sudo -n -v in a new tab: "a password is required"
```

Example: `setup-machine` asks for the password once, then installs for a while.
