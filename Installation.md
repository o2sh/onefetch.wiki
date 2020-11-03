This wiki page will guide you through getting onefetch working on your system.

[![Packaging status](https://repology.org/badge/vertical-allrepos/onefetch.svg)](https://repology.org/project/onefetch/versions)

# Table of Contents

* [Universal Install](#universal-install)
    * [Build from source](#build-from-source)
    * [Cargo](#cargo)
    * [Snap](#snap)
* [OS/Distro Packages](#osdistro-packages)
    * [Windows](#windows-scoop)
    * [macOS](#macos-homebrew)
    * [Arch](#arch-aur)
    * [NixOS](#nixos)
    * [NetBSD](#netbsd)
    * [openSUSE](#openSUSE-Leap-or-Tumbleweed)
    * [Void Linux](#void-linux)

# Universal

If your architecture is supported by the pre-built binaries found on the [releases page](https://github.com/o2sh/onefetch/releases):
download the corresponding file and add it to your `$PATH`.

## Cargo

First, install [Rust](https://www.rust-lang.org/tools/install) (using the recommended `rustup` installation method) and then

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

# OS/Distro Packages

## Windows (Scoop)

Onefetch is available from the "Extras" bucket and once you have installed [Scoop](https://scoop.sh/). Onefetch can be installed like so:

```bash
scoop bucket add extras
scoop install onefetch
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

## NetBSD

Install it from the official repositories.

- `pkg_add onefetch`

## openSUSE Leap or Tumbleweed

Install it from the official repositories.

- `zypper install onefetch`

## Void Linux

Install it from the official repositories

- `sudo xbps-install -S neofetch`
