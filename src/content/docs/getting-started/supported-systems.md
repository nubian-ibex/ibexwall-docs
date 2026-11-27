---
title: "Supported systems"
description: "Which distributions, desktops and derived systems IbexWall works on, and how well each is covered."
sidebar:
  order: 3
---

## Covered by the test matrix

Every release runs automated virtual-machine tests for these:

- Fedora 44 and 45
- Ubuntu 24.04 LTS and 26.04
- Debian 13
- Arch Linux

Desktops in the matrix: GNOME, KDE Plasma and Hyprland, with Xfce as best effort, on Wayland and X11.

## Checked by hand (2026-11, v0.7.x)

On real desktops we installed IbexWall, ran the first-run wizard, the checks, the password prompt, the session agent at login and an undo, and ran the scans that each machine's tools allow (nmap, rkhunter, ClamAV and YARA):

- Fedora 45, KDE Plasma (Wayland)
- Ubuntu 26.10, KDE Plasma (Wayland)
- Debian 13, GNOME (Wayland)
- EndeavourOS (Arch), KDE Plasma (Wayland)

The desktop app and the command line were also used to start scans on all of these.

## Partially covered

- openSUSE Leap 16.1: the core package works (daemon, checks, audit trail verified). The desktop package is not installable yet, because the WebKitGTK dependency has a different package name there; support is planned.
- Scans while SELinux is enforcing are verified on Fedora, with the `ibexwall-selinux` module shipped by the package.

## Known not to work

- **Systems without systemd**, such as Gentoo, Calculate Linux or antiX: the binaries run, but the daemon, the plugins and their sandbox are systemd services, and their units are how IbexWall keeps everything reversible. There is no OpenRC support planned.
- **Kernels without BTF**: the connection monitor behind "Apps and network" runs in a degraded mode.
- **Immutable server systems**, such as Flatcar: no graphical session and no package manager to install the packages with.

## Derived distributions

A derivative of a covered family works when it ships systemd, polkit and nftables, as EndeavourOS and Omarchy (Arch) do. The confinement modules follow the base: AppArmor on Debian and Ubuntu derivatives, SELinux on Fedora and RHEL derivatives. On a derivative, install the packages built for its base and report anything that behaves differently.
