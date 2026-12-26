# MooShark CLI binary repository

This repository contains installable x86_64 packages and repository metadata
for MooShark CLI. It contains release binaries, not the application source code.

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

## Debian and Ubuntu

Download the `.deb` from this repository, then install it with:

```sh
sudo apt install ./mooshark-cli_0.1.0-6_amd64.deb
```

This build requires glibc 2.39 or newer (Ubuntu 24.04+ / current Debian).

## Fedora and other RPM-based distributions

Download the `.rpm` from this repository, then install it with:

```sh
sudo dnf install ./mooshark-cli-0.1.0-6.x86_64.rpm
```

The RPM requires glibc 2.39+ and `ffmpeg` (including `ffplay`). On Fedora,
enable a repository that provides FFmpeg if it is not already available.

Direct package downloads:

- [Debian/Ubuntu `.deb`](packages/debian/mooshark-cli_0.1.0-6_amd64.deb)
- [RPM `.rpm`](packages/rpm/mooshark-cli-0.1.0-6.x86_64.rpm)
