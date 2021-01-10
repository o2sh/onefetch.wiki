This wiki page will guide you through getting onefetch working on your system.

[![Packaging status](https://repology.org/badge/vertical-allrepos/onefetch.svg)](https://repology.org/project/onefetch/versions)

# Table of Contents

* [Universal Install](#universal-install)
    * [Cargo](#cargo)
    * [Snap](#snap)
    * [Build from source](#build-from-source)
* [OS/Distro Packages](#osdistro-packages)
    * [macOS](#macos--linux-homebrew)
    * [Ubuntu](#ubuntu-ppa)
    * [Arch](#arch-aur)
    * [Windows](#windows-scoop)
    * [NixOS](#nixos)
    * [NetBSD](#netbsd)
    * [openSUSE](#openSUSE-Leap-or-Tumbleweed)
    * [Void Linux](#void-linux)
    * [FreeBSD](#freebsd)

# Universal

If your architecture is supported by the pre-built binaries, you can download them from the [releases page](https://github.com/o2sh/onefetch/releases).

## Cargo

First, install `rustup` to get the `rust` compiler installed on your system (using the recommended `curl https://sh.rustup.rs -sSf | sh -s` installation method) and then

```bash
cargo install onefetch
```

This method will build the binary from source.

To update, run

```bash
cargo install onefetch --force
```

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

## Build from source

```sh
git clone https://github.com/o2sh/onefetch
cd onefetch
cargo build --release
cargo run --release -- start

```

# OS/Distro Packages

## MacOS & Linux (HomeBrew)
For both macOS and Linux

```bash
brew install onefetch
```

To update, run

```bash
brew upgrade onefetch
```

## Ubuntu (ppa)

For versions 18.04 and up:

```bash
sudo add-apt-repository ppa:o2sh/onefetch
sudo apt-get update && sudo apt-get install onefetch
```

## Arch (AUR)

```sh
> git clone https://aur.archlinux.org/onefetch.git
> cd onefetch
> makepkg -si
```

If you're using an AUR helper you can install directly from that, for example (in the case of [yay](https://github.com/Jguer/yay)), run

`yay -S onefetch`

## Windows (Scoop)

Onefetch is available from the "Extras" bucket and once you have installed [Scoop](https://scoop.sh/). Onefetch can be installed like so:

```bash
scoop bucket add extras
scoop install onefetch
```

## NixOS

Install it from the official repositories

- `nix-env -i onefetch`

## NetBSD

Install it from the official repositories.

- `pkg_add onefetch`

## openSUSE Leap or Tumbleweed

Install it from the official repositories.

- `zypper install onefetch`

## Void Linux

Install it from the official repositories

- `sudo xbps-install -S onefetch`

## FreeBSD

Install it from the official repositories

- `pkg install onefetch`