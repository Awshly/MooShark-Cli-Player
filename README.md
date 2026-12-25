# MooShark CLI binary repository

This repository contains the x86_64 Arch Linux package and Pacman database for
MooShark CLI. It contains installable binaries and repository metadata, not the
application source code.

![MooShark CLI running in a terminal](mooshark-screenshot.svg)

## Install on Arch Linux or CachyOS

Add this to `/etc/pacman.conf`:

```ini
[mooshark]
Server = https://raw.githubusercontent.com/awshly/MooShark-Cli-Player/main/$arch
SigLevel = Optional
```

Then install or update:

```sh
sudo pacman -Syu mooshark-cli
```

The package depends on `ffmpeg` for audio playback. The repository package is
currently unsigned; `SigLevel = Optional` allows Pacman to install it without a
signature. For a public repository, users should verify the download source and
repository owner.

The player supports directory browsing, queue add/remove/clear, M3U playlist
save/load, playback progress, volume controls, repeat modes, and shuffle.
Press `l` in the queue to browse saved playlists and load one with `Enter`.
Playlists are stored under `~/.config/mooshark/playlists/`.
