[Transmission](https://www.transmissionbt.com/) is a light-weight and cross-platform BitTorrent client.

## Installation

There are several ways to install Transmission depending on the system we are using.
We are interested in installing the daemon (or headless) which can then can be used along with the app.
Alternatives with GUI can be found which don't run a service in the background (but can connect to if desired), but this are going to be left out.

- [Ubuntu](https://packages.ubuntu.com/search?keywords=transmission)
- [Debian](https://packages.debian.org/search?keywords=transmission)
- [Arch](https://archlinux.org/packages/extra/x86_64/transmission-cli/)
- [Gentoo](https://packages.gentoo.org/packages/net-p2p/transmission)
- [Docker (image by LinuxServer.io)](https://docs.linuxserver.io/images/docker-transmission)

## Configuration

We can follow guides from the [Arch Wiki](https://wiki.archlinux.org/title/transmission) or [LinuxServer.io docs](https://docs.linuxserver.io/images/docker-transmission), to mention a few.

Most important is to configure an RPC **user** and **password**. Which then will be used to gain access through the app.