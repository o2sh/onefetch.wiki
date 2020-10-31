This wiki page will guide you through getting onefetch working on your system.

[![Packaging status](https://repology.org/badge/vertical-allrepos/onefetch.svg)](https://repology.org/project/onefetch/versions)

The first and most universal way of installing onefetch is by downloading/cloning the latest release and running the Makefile with `make install`.

# Table of Contents

* [Universal Install](#universal-install)
    * [Cargo](#cargo)
* [OS/Distro Packages](#osdistro-packages)
    * [Snap](#snap)
    * [macOS (Homebrew)](#macos-homebrew)
    * [Arch](#arch-aur)
    * [NixOS](#nixos)
    * [NetBSD](#netbsd)
    * [openSUSE](#openSUSE-Leap-or-Tumbleweed)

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

