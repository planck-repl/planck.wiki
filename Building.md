This page list notes for building on various target operating systems. Please feel free to add notes for any new operating system you have built Planck on.

# Build Tooling

Ensure that the following build tools are available.

- `javac`, `maven`, `lein`
- `clang`, `make`, `cmake`, `pkg-config`, `xxd`

# Dependencies

Add the needed libraries.

## Arch

```
pacman -S webkitgtk libzip zlib
```

## Centos 7

```
sudo yum install webkitgtk3-devel libzip-devel libcurl-devel
```

## Debian 8 

```
sudo apt-get install javascriptcoregtk-4.0 libglib2.0-dev libzip-dev libcurl4-gnutls-dev libicu-dev
```

## macOS

```
brew install libzip icu4c
```

## NixOS

(WIP) Not sure if `webkitgtk` needed, and `CURL` is not being found by `cmake`
```
nix-env -iA nixos.webkitgtk nixos.glib nixos.pcre nixos.libzip nixos.icu nixos.curl
```

## Ubuntu 14.04

```
sudo apt-get install javascriptcoregtk-3.0 libglib2.0-dev libzip-dev libcurl4-gnutls-dev libicu-dev
```

## Ubuntu 16.04

```
sudo apt-get install javascriptcoregtk-4.0 libglib2.0-dev libzip-dev libcurl4-gnutls-dev libicu-dev
```