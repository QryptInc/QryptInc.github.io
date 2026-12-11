+++
menuTitle = "RNG Tools"
title = "RNG Tools"
date = 2021-10-07T11:14:08-04:00
weight = 1
disableToc = "true"
+++

## Using Qrypt's Quantum Entropy in RNG Tools

_rng-tools_ is a utility that injects entropy from hardware sources, prngs, and http streams into system devices. Qrypt's Quantum Entropy service is a random source option in _rng-tools_, so quantum entropy can be injected into system devices such as '/dev/random', '/dev/urandom', and user-defined nodes or files.

This integration requires an access token. To request one, {{< externalLink link="https://www.qrypt.com/contact/" text="contact Qrypt" >}}.

More information about _rng-tools_ can be found on the {{< externalLink link="https://github.com/nhorman/rng-tools" text="rng-tools GitHub" >}} and the {{< externalLink link="https://wiki.archlinux.org/title/Rng-tools" text="rng-tools wiki page" >}}.

---

## Installation

To use Qrypt's Quantum Entropy service in _rng-tools_, _rng-tools_ must be installed and configured.

Clone the latest _rng-tools_ master from GitHub.

```bash
git clone https://github.com/nhorman/rng-tools
```

Install _rng-tools_ dependencies. Additional packages may be required, depending on linux distro. The configure script below will name any missing packages it encounters.

```bash
sudo apt install \
    autoconf \
    automake \
    pkg-config \
    make \
    libtool \
    libxml2-dev \
    libssl-dev \
    libcurl4-openssl-dev \
    libp11-dev \
    librtlsdr-dev \
    libusb-1.0-0-dev \
    libjansson-dev \
    libcap-dev
```

Add `--disable-dependency-tracking` to the './configure' command if needed.

```bash
./autogen.sh
./configure
make
sudo make install
```

Verify installation.

```bash
which rngd
```

## Command Line Usage

The resulting 'rngd' executable can run directly to start either a daemon or a foreground process. By default, 'rngd' will run as a background daemon and attempt to use the 'hwrng', 'rdrand', 'pkcs11', and 'rtlsdr' random sources.

To run 'rngd' using exclusively Qrypt's Quantum Entropy, save the Qrypt access token to `/etc/qrypt.token`, readable only by root (`sudo chmod 600 /etc/qrypt.token`), then run the following command. This will run 'rngd' as a foreground process with the Qrypt source enabled and all other entropy sources disabled. 'rngd' will send its random to the /dev/random device.

Note that 'sudo' is needed because adding entropy to the kernel pool requires root privileges.

```
sudo rngd -f -x hwrng -x rdrand -x pkcs11 -x rtlsdr -x jitter -x rndr -x darn -n qrypt
```

Command line options:
{{< rngd/rngd-options >}}

## Service Usage

_rng-tools_ comes with a 'rngd.service' file for setting up a systemd service. To configure rngd to automatically start the Qrypt source on boot, follow these steps:

Save the Qrypt access token to `/etc/qrypt.token`, readable only by root (`sudo chmod 600 /etc/qrypt.token`). Then, edit 'rngd.service' to add the Qrypt arguments.

Note that 'sudo' is needed in the following commands because they change system services and the token file is readable only by root.

```
[Unit]
Description=Hardware RNG Entropy Gatherer Daemon
ConditionVirtualization=!container

# The '-f' option is required for the systemd service 'rngd' to work with Type=simple
[Service]
Type=simple
ExecStart=<rngd install path> -f -x hwrng -x rdrand -x pkcs11 -x rtlsdr -x jitter -x rndr -x darn -n qrypt

[Install]
WantedBy=multi-user.target
```

Copy the 'rngd' service to systemd.

```
sudo cp rngd.service /etc/systemd/system/rngd.service
sudo chmod 644 /etc/systemd/system/rngd.service
```

Start the 'rngd' service.

```
sudo systemctl daemon-reload
sudo systemctl start rngd
```

Verify the 'rngd' service is running properly.

```
sudo systemctl status rngd
```

Enable the 'rngd' service for it to start on system boot.

```
sudo systemctl enable rngd
```
