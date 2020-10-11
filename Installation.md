This wiki page will guide you through getting onefetch working on your system.

[![Packaging status](https://repology.org/badge/vertical-allrepos/onefetch.svg)](https://repology.org/project/onefetch/versions)

The first and most universal way of installing onefetch is by downloading/cloning the latest release and running the Makefile.

# Table of Contents

* [Universal Install](#universal-install)
    * [Latest](#latest)
* [OS/Distro Packages](#osdistro-packages)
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

## MacOS & Linux (HomeBrew)

 - Install onefetch with Homebrew
    - `brew update` then `brew install onefetch`

## Arch (AUR)

```sh
> git clone https://aur.archlinux.org/onefetch.git
> cd onefetch
> makepkg -si
```

## NixOS

Install it from the official repositories

- `sudo nix-env -i onefetch`

## openSUSE Leap or Tumbleweed

Install it from the official repositories.

- `sudo zypper install onefetch`

## NetBSD

Install it from the official repositories.

- `pkg_add onefetch`

