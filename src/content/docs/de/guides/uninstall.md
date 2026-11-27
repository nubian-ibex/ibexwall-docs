---
title: "Deinstallieren"
description: "Entfernen Sie IbexWall, sehen Sie, was automatisch rückgängig gemacht wird, und löschen Sie, was zurückbleibt."
sidebar:
  order: 6
---

Das Entfernen von IbexWall macht rückgängig, was IbexWall geändert hat, und behält Ihre Daten, bis Sie sie endgültig löschen.

## Was beim Entfernen geschieht

Bevor die Dateien verschwinden, nimmt das Paket keine Verbindungen mehr an und führt `ibexwalld --cleanup` aus. Die Bereinigung:

- macht jede noch wirksame Änderung rückgängig, die neueste zuerst, anhand des jeweiligen Snapshots: Kernel-Einstellungen, Modulsperren, Drop-in-Dateien, Units, Browser-Richtlinien und Firewall-Regeln;
- entfernt, was von der nftables-Tabelle von IbexWall übrig ist (`table inet ibexwall`);
- rührt nie eine Tabelle oder Datei an, die nicht zu IbexWall gehört.

Danach werden die Units gestoppt und deaktiviert.

Eine Änderung, die sich nicht rückgängig machen lässt, wird gemeldet und hält den Rest nicht auf, und das Entfernen selbst schlägt nicht fehl. Eine Einstellung, die sich erst nach einem Neustart rückgängig machen lässt (das Verbot von `kexec` ist eine), bleibt bis zum Neustart wirksam.

## Die Pakete entfernen

Entfernen Sie alles, was Sie installiert haben.

### Fedora

```sh
sudo dnf remove ibexwall ibexwall-desktop ibexwall-mcp ibexwall-selinux
```

### Ubuntu und Debian

```sh
sudo apt remove ibexwall ibexwall-desktop ibexwall-mcp ibexwall-apparmor
```

Die AppArmor-Profile werden entladen, und ihre Verknüpfungen in `/etc/apparmor.d` werden mit dem Paket entfernt.

### Arch Linux

```sh
sudo pacman -R ibexwall-desktop ibexwall-mcp ibexwall
```

## Was bleibt

Der Zustand von IbexWall bleibt: Datenbank und Snapshots, die Audit-Kette und Ihre Einstellungen in `/etc/ibexwall`. So können Sie neu installieren und dort weitermachen, wo Sie waren.

Unter Debian und Ubuntu entfernt ein Purge diese Daten:

```sh
sudo apt purge ibexwall ibexwall-desktop ibexwall-mcp ibexwall-apparmor
```

Fedora und Arch haben kein Purge. Um die Daten zu löschen, entfernen Sie die Verzeichnisse selbst, nachdem die Pakete entfernt wurden:

```sh
sudo rm -rf /var/lib/ibexwall /var/lib/ibexwall-mcp /etc/ibexwall
```

:::caution
Dies löscht die Audit-Kette und Ihre Snapshots endgültig. Wenn Sie eine Aufzeichnung dessen möchten, was IbexWall getan hat, kopieren Sie vorher `/var/lib/ibexwall`.
:::

Die Pakete rühren Ihr Home-Verzeichnis nicht an. Wenn Sie einen KI-Assistenten verwendet haben, liegt das Protokoll seiner Aufrufe unter `~/.local/state/ibexwall/mcp-audit.jsonl`; löschen Sie es, wenn Sie es nicht mehr möchten.

## Prüfen, dass nichts übrig ist

Nach dem Entfernen prüft die Testmatrix, dass keine IbexWall-Unit, kein Prozess, keine Datei und keine Kernel-Einstellung übrig ist. Sie können selbst nachsehen:

```sh
systemctl list-units 'ibexwall*'
sudo nft list tables
```

Der zweite Befehl sollte `inet ibexwall` nicht anzeigen.
