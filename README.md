# kacmander apt repository

Debian package repository for [kacmander](https://github.com/matusfm/kacmander),
a text-mode dual-panel file manager (fork of GNU Midnight Commander).

## Install

```bash
sudo curl -fsSL -o /usr/share/keyrings/kacmander.gpg https://matusfm.github.io/kacmander-apt/kacmander.gpg && sudo curl -fsSL -o /etc/apt/sources.list.d/kacmander.sources https://matusfm.github.io/kacmander-apt/kacmander.sources
```

```bash
sudo apt update && sudo apt install kacmander
```

Upgrades come with the normal `sudo apt update && sudo apt upgrade`.

## Notes

- amd64 only for now.
- Packages are signed with the repository key (`kacmander.gpg`).
- The package conflicts with the official `mc` package, because both install configuration and data to the same places.
- Translations are not included; the program is in English only.
