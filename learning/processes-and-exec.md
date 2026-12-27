# exec

`exec` swaps the program inside a process, instead of starting a new process.

## How it works

A process is a wrapper with a number (PID). A program runs inside it.

```
without exec    [200 bash] 💤 waits
                    └─ [201 zsh] 💬          exit → back to 200

with exec       [200 bash] ══▶ [200 zsh] 💬  exit → 200 is gone
```

Only the program changes. The number, the current folder and background children
stay, so clean those up first if the new program shouldn't have them.

Use it when a script is done and another program should take over.

## Try it

```sh
bash          # a practice shell
echo $$       # its number
exec zsh
echo $$       # same number
exit
```

Example: `setup-machine` ends with `exec /bin/zsh -l` to get a fresh shell.
