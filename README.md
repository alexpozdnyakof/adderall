<p align="center"><img src="hero.jpg" alt="adderall" width="100%"></p>

<h1 align="center">adderall</h1>

---

A utility for keeping devices on your network awake over SSH. Supports macOS, Linux and Android.

## Motivation

I have a lot of devices in my home network that I use for work, and I got tired of spending time waking each of them up during the day or managing their sleep modes by hand — so the idea of a terminal utility that does it for me seemed like a convenient one.

## Usage

`adderall` runs from a single machine (the controller) and manages the rest over SSH. Hosts are stored in `hosts.conf` next to the script as `name|type|ssh_target` lines.

```bash
adderall on       # hosts stay awake (and unlocked) until told otherwise
adderall off      # release the hold; hosts sleep per their own timers
adderall status   # reachability and current mode of every host
```

Managing the host list:

```bash
adderall list                             # show configured hosts
adderall add <name> <ssh_target> [type]   # add a host; the type is auto-detected
adderall remove <name>                    # remove a host
```

What `on` does per platform:

| Platform | Mechanism |
| --- | --- |
| macOS | `caffeinate -dims` in the background (system and display stay awake) |
| Linux | `systemd-inhibit` block lock (sleep, idle and lid close) + screen locker disabled |
| Android (Termux) | `termux-wake-lock` |

`off` releases the hold; no forced suspend is sent — every machine falls asleep according to its own power settings. Hosts are handled in parallel, and an unreachable host produces a warning without aborting the rest.

### Requirements

- SSH key access to every managed host (aliases from `~/.ssh/config` work as targets)
- Linux hosts: passwordless sudo for `systemd-inhibit` (add a `NOPASSWD` entry in `/etc/sudoers.d/`)
- Android: [Termux](https://f-droid.org/packages/com.termux/) with `openssh` and `termux-api`, sshd running (e.g. autostarted via Termux:Boot), battery optimization disabled for Termux

### Installation

Clone the repo and symlink the script into your `PATH`:

```bash
git clone https://github.com/alexpozdnyakof/adderall.git
ln -s "$PWD/adderall/adderall" ~/.local/bin/adderall
```
