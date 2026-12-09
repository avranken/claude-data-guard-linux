# Claude Code data guard: Linux build

This repository holds release files only. It has no source code.

The data guard stops Claude Code from reading research data folders and from
running interpreters directly. It runs before every action Claude takes. This
is the Linux build of it, for Claude Code cloud sessions (Ubuntu 24.04,
x86_64). The Windows build and the source are kept elsewhere.

## What is here

Each release holds two files:

- `guard-linux-x64.tar.gz`: the guard, as `bin/guard.exe` with its libraries
- `guard-linux-x64.tar.gz.sha256`: its SHA-256 checksum

The checksum is also in the release notes.

## How it is used

The organisation's shared cloud environment downloads the archive in its
setup script, checks it against the checksum, unpacks it into
`/opt/claude-data-guard` and links `guard.exe` onto the PATH. Claude Code's
managed settings then call it before every tool call.

You do not need to download anything here yourself.

## Verifying a download

    sha256sum -c guard-linux-x64.tar.gz.sha256

## Licence

MIT.
