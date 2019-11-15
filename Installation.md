This wiki page will guide you through getting onefetch working on your system.

The first and most universal way of installing onefetch is by downloading/cloning the latest release and running the Makefile.

### Universal

Clone the repository and install to
- `/usr/local/bin` with `make install`.
- `~/.cargo/bin` with `cargo install --path .`

*Note that `rustc` >= 1.36 is required to compile onefetch.*

Or get the binary from [here](https://github.com/o2sh/onefetch/releases) and add it to your $PATH.

### MacOs (HomeBrew)

 - Install onefetch with Homebrew
    - `brew update` then `brew install onefetch`

### Arch (AUR)

```sh
> git clone https://aur.archlinux.org/onefetch.git
> cd onefetch
> makepkg -si
```