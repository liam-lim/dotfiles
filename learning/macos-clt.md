# macOS Command Line Tools (CLT)

Apple's package with git, make, compilers and more. A blank Mac doesn't have it.

## git is there, but it's not git

`/usr/bin/git` is a shim: a small program that finds the real one and runs it.

```
/usr/bin/                    SHIMS, on every Mac
├── git     ─┐
├── make     ├─ all the same file, it only looks at which name you used
├── clang   ─┘
└── ...

/Library/Developer/CommandLineTools/usr/bin/      REAL, only after installing CLT
├── git
├── make
├── clang
└── ...
```

## What happens when you type git

```
git clone ...
    │
    ▼
PATH                 /opt/homebrew/bin   no git here
                     /usr/bin            found ✅
    │
    ▼
/usr/bin/git         the shim: "where are the real tools?"
    │
    ▼
xcode-select         the saved answer: one folder
    │
    ├── folder found  ──▶  <folder>/usr/bin/git  ──▶  runs ✅
    │
    └── no folder     ──▶  popup "install the tools?"  ──▶  waits for a click ❌
```

So a script can't just check that `/usr/bin/git` exists, it always does.

## Switching

A Mac can have two sets of tools. `xcode-select` points at one of them.

```
                    ┌──▶  /Library/Developer/CommandLineTools      CLT, small
xcode-select  ──────┤
                    └──▶  /Applications/Xcode.app/Contents/Developer   Xcode, huge
```

Switching moves the arrow. The shims and PATH stay the same.

```sh
xcode-select -p                                                 # print the folder
sudo xcode-select --switch /Library/Developer/CommandLineTools  # move the arrow
```

## Install without the popup

`softwareupdate` is the command version of System Settings → Software Update. It can
install the CLT, but normally leaves them out of its list. An empty marker file
makes it list them (a trick from Homebrew's installer).

```
no marker      softwareupdate -l   ──▶  (not listed)
with marker    softwareupdate -l   ──▶  * Label: Command Line Tools for Xcode 27.3
                                                 └──────────── name ────────────┘
```

```sh
marker=/tmp/.com.apple.dt.CommandLineTools.installondemand.in-progress

touch "$marker"                    # 1 make them show up
softwareupdate -l                  # 2 find the name
sudo softwareupdate -i "<name>"    # 3 install
rm "$marker"                       # 4 clean up
```

Example: `install_clt` in `setup-machine`.
