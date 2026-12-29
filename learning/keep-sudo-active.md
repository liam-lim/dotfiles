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

## Why the script benefits from the loop

The script and the loop never talk to each other. They share a note that sudo
keeps on disk: **the last time it accepted you**. There is one note per user and
terminal tab.

```
┌─ tab 1 (ttys001) ─────────┐      ┌─ tab 2 (ttys002) ─┐
│ [100 zsh]                 │      │ [300 zsh]         │
│     └─ [200 script]       │      │                   │
│           └─ [201 loop]   │      │                   │
└─────────────┬─────────────┘      └─────────┬─────────┘
              ▼                              ▼
   note: last OK 10:04 🔓           no note yet 🔒
```

Each time you run `sudo`, it checks how old the note is:

```
less than 5 minutes old    no password needed
older, or no note          asks for your password
```

The loop keeps the note new, so it never gets 5 minutes old:

```
10:04   script runs sudo -v, you type the password    note: 10:04
10:05   loop runs sudo -n -v                          note: 10:05
10:06   loop runs sudo -n -v                          note: 10:06
 ...
10:30   script runs a sudo command: note is new, no password asked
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
note. (sudo also saves the PID of the tab's first process, because tty names
get reused.)

The loop uses two lists. Both are data, not processes:

```
               where            looked up by    what the loop does
process list   kernel memory    PID             reads it: is 200 still there?
sudo's note    file on disk     user + tty      changes the time to now
```

See it yourself:

```sh
tty           # this tab's tty
sudo -v       # type your password
sudo -n -v    # no output: remembered
              # now run sudo -n -v in a new tab: "a password is required"
```
