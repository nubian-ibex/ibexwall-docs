---
title: "IbexWall installieren"
description: "Installieren Sie die IbexWall-Pakete unter Fedora, Ubuntu, Debian oder Arch Linux."
sidebar:
  order: 1
---

:::note
Diese Schritte beschreiben die Pakete der Version 1.0. Version 1.0 ist noch nicht veröffentlicht, daher gibt es heute nichts herunterzuladen. Die Pakete werden jedem Release auf der [Releases-Seite bei GitHub](https://github.com/nubian-ibex/ibexwall/releases) angehängt. Ein Paket-Repository (COPR, PPA, OBS oder AUR) gibt es noch nicht; diese sind geplant.
:::

## Unterstützte Distributionen

IbexWall wird in virtuellen Maschinen unter Fedora, Ubuntu 24.04, Ubuntu 26.04, Debian und Arch Linux getestet. Darauf basierende Distributionen wie EndeavourOS oder Omarchy auf der Arch-Seite sollten funktionieren, werden aber von Hand geprüft und nicht in der Testmatrix.

IbexWall benötigt systemd, polkit und nftables. Die Pakete hängen davon ab, daher installiert Ihr Paketmanager sie, falls sie fehlen.

## Die Pakete

IbexWall besteht in jeder Familie aus drei Paketen und einem optionalen vierten.

- `ibexwall`: der Daemon (`ibexwalld`), die Kommandozeile (`ibexctl`), der Resolver für sicheres DNS, die Plugins, die systemd-Units, die polkit-Richtlinie und die benötigten Benutzer.
- `ibexwall-desktop`: das Fenster, das Symbol im Systembereich und der Sitzungsagent, der Benachrichtigungen anzeigt. Es hängt von `ibexwall` in derselben Version sowie von GTK 3 und WebKitGTK 4.1 ab.
- `ibexwall-mcp`: der Server, über den ein KI-Assistent Ihren Status lesen kann. Sie brauchen ihn nur, wenn Sie [Eine KI verbinden](/de/guides/connect-an-ai/) nutzen möchten.
- `ibexwall-apparmor` unter Debian und Ubuntu oder `ibexwall-selinux` unter Fedora: Richtlinien, die den Resolver, den MCP-Server und die Plugins einschränken. Arch liefert keines von beiden.

Empfohlen, aber nicht erforderlich: `chrony` (für das Plugin für sichere Zeit) sowie `firewalld` oder `ufw` (damit die Firewall-Seite die Firewall steuern kann, die Sie bereits verwenden).

## Fedora

Laden Sie die Pakete aus dem Release herunter und installieren Sie sie aus dem Ordner, in dem Sie sie gespeichert haben.

```sh
sudo dnf install ./ibexwall-*.rpm
```

Damit wird alles in dem Ordner installiert, auch `ibexwall-selinux`. Wenn Sie nur einige davon möchten, geben Sie die Dateinamen an, statt den Platzhalter zu verwenden.

## Ubuntu und Debian

```sh
sudo apt install ./ibexwall_*.deb ./ibexwall-desktop_*.deb ./ibexwall-apparmor_*.deb
```

Fügen Sie `./ibexwall-mcp_*.deb` hinzu, wenn Sie den Server für Assistenten möchten. Wenn Sie `apt` die Dateipfade übergeben, kann es die Abhängigkeiten aus Ihren normalen Paketquellen holen.

## Arch Linux

```sh
sudo pacman -U ibexwall-*.pkg.tar.zst
```

Wie unter Fedora geben Sie die Dateien einzeln an, wenn Sie nicht alle möchten.

## Was die Installation einschaltet

Die Installation legt nur Benutzer und Verzeichnisse an und schaltet Sockets ein: den Steuerungs-Socket (`/run/ibexwall/core.sock`) und einen Socket pro Plugin. Ein Socket kostet nichts, bis sich etwas mit ihm verbindet; dann startet systemd das Programm dahinter.

Die Installation wendet keine Änderung von IbexWall an. Ihre Firewall, Ihr DNS, Ihre Kernel-Einstellungen und Units bleiben, wie sie waren. Jede Änderung braucht weiterhin einen Plan und Ihre Zustimmung. Der Resolver für sicheres DNS, der Verbindungsmonitor, der MCP-Server und der Sitzungsagent bleiben aus, bis sie verwendet werden.

## Die Anwendung starten

Öffnen Sie **IbexWall** aus dem Anwendungsmenü oder führen Sie Folgendes aus:

```sh
ibexwall-desktop
```

Ohne das Desktop-Paket können Sie die Kommandozeile verwenden. `ibexctl status` zeigt, dass der Daemon antwortet, und `ibexctl tui` öffnet eine Oberfläche im Terminal. Siehe [Die Kommandozeile](/de/guides/command-line/).

## Einen Download prüfen

Releases enthalten Prüfsummen, Signaturen, eine Software-Stückliste (SBOM) und eine Herkunftserklärung. Prüfen Sie diese vor der Installation. Die Schritte stehen unter [Release-Prüfung](/reference/release-verification/).

## Aktualisieren

Installieren Sie die neueren Pakete auf dieselbe Weise wie die ersten. Das Upgrade startet den Daemon und die Plugin-Dienste mit den neuen Dateien neu. Ihre vorgenommenen Änderungen, Ihr Verlauf und Ihre Firewall-Regeln bleiben erhalten.

Wie Sie IbexWall entfernen, steht unter [Deinstallieren](/de/guides/uninstall/).
