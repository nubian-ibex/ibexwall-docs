---
title: "Unterstützte Systeme"
description: "Auf welchen Distributionen, Desktops und abgeleiteten Systemen IbexWall läuft, und wie gut jedes abgedeckt ist."
sidebar:
  order: 3
---

## Von der Testmatrix abgedeckt

Jede Version führt automatisierte Tests in virtuellen Maschinen für diese aus:

- Fedora 44 und 45
- Ubuntu 24.04 LTS und 26.04
- Debian 13
- Arch Linux

Desktops der Matrix: GNOME, KDE Plasma und Hyprland, mit Xfce als best effort, unter Wayland und X11.

## Von Hand geprüft (2026-11, v0.7.x)

Auf echten Desktops haben wir IbexWall installiert, den Assistenten der ersten Nutzung, die Prüfungen, die Passwortabfrage, den Sitzungsagenten beim Anmelden und ein Rückgängigmachen ausgeführt, sowie die Prüfungen, die die Werkzeuge der jeweiligen Maschine zulassen (nmap, rkhunter, ClamAV und YARA):

- Fedora 45, KDE Plasma (Wayland)
- Ubuntu 26.10, KDE Plasma (Wayland)
- Debian 13, GNOME (Wayland)
- EndeavourOS (Arch), KDE Plasma (Wayland)

Die App und die Befehlszeile haben auf allen diesen auch Prüfungen gestartet.

## Teilweise abgedeckt

- openSUSE Leap 16.1: das Kernpaket funktioniert (Dienst, Prüfungen und Audit-Kette geprüft). Das Desktop-Paket ist noch nicht installierbar, weil die WebKitGTK-Abhängigkeit dort einen anderen Paketnamen trägt; Unterstützung ist geplant.
- Prüfungen mit SELinux im Enforcing-Modus sind auf Fedora geprüft, mit dem vom Paket mitgelieferten Modul `ibexwall-selinux`.

## Bekannt nicht funktionierend

- **Systeme ohne systemd**, wie Gentoo, Calculate Linux oder antiX: die Binärdateien laufen, aber der Dienst, die Plugins und deren Isolierung sind systemd-Dienste, und sie halten alles rückgängig machbar. OpenRC ist nicht geplant.
- **Kernel ohne BTF**: der Verbindungsmonitor hinter „Apps und Netz“ läuft im eingeschränkten Modus.
- **Unveränderliche Server-Systeme**, wie Flatcar: keine grafische Sitzung und kein Paketmanager zur Installation.

## Abgeleitete Distributionen

Ein Ableger einer abgedeckten Familie funktioniert, wenn er systemd, polkit und nftables mitbringt, wie EndeavourOS und Omarchy (Arch). Die Isolierungsmodule folgen der Basis: AppArmor bei Debian- und Ubuntu-Ablegern, SELinux bei Fedora- und RHEL-Ablegern. Installieren Sie auf einem Ableger die Pakete für seine Basis und melden Sie alles, was sich anders verhält.
