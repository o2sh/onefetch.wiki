This wiki page will guide you through getting onefetch working on your system.

[![Packaging status](https://repology.org/badge/vertical-allrepos/onefetch.svg)](https://repology.org/project/onefetch/versions)

The first and most universal way of installing onefetch is by downloading/cloning the latest release and running the Makefile.

# Table of Contents

* [Universal Install](#universal-install)
    * [Latest](#latest)
* [OS/Distro Packages](#osdistro-packages)
    * [Snap] (#snap)
    * [macOS (Homebrew)](#macos-homebrew)
    * [Arch](#arch-aur)
    * [NixOS](#nixos)
    * [NetBSD](#netbsd)
    * [openSUSE](#openSUSE-Leap-or-Tumbleweed)

# Universal

## Latest

Clone the repository and install to
- `/usr/local/bin` with `make install`.
- `~/.cargo/bin` with `cargo install --path .`

*Note that `rustc` >= 1.44 is required to compile onefetch.*

Or get the binary from [here](https://github.com/o2sh/onefetch/releases) and add it to your $PATH.

# OS/Distro Packages

## Snap

For a system with Snap installed, run

```bash
snap install onefetch
```

The stable version will be installed for you automatically.

If you want to install the nightly build, run

```bash
snap install onefetch --edge
```

## MacOS & Linux (HomeBrew)
For both macOS and Linux

```bash
brew install onefetch
```

To update, run

```bash
brew upgrade onefetch
```

## Arch (AUR)

```sh
> git clone https://aur.archlinux.org/onefetch.git
> cd onefetch
> makepkg -si
```

If you're using an AUR helper you can install directly from that, for example (in the case of [yay](https://github.com/Jguer/yay)), run

`yay -S onefetch`

## NixOS

Install it from the official repositories

- `nix-env -i onefetch`

## openSUSE Leap or Tumbleweed

Install it from the official repositories.

- `zypper install onefetch`

## NetBSD

Install it from the official repositories.

- `pkg_add onefetch`

