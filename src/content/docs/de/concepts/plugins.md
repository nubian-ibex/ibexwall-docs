---
title: "Plugins"
description: "Was ein Plugin ist, was die 32 offiziellen abdecken und was ein Plugin tun darf."
sidebar:
  order: 2
---

Jede Schutzfunktion in IbexWall ist ein Plugin. Ein Plugin liest einen Teil Ihres Systems, meldet Befunde und beschreibt, wenn es etwas beheben kann, die Änderung. Es wendet die Änderung nie selbst an: Das tut der Kern, nach demselben Ablauf aus [Plan, Snapshot, Genehmigung und Rückgängigmachen](/de/concepts/plans-and-rollback/) wie bei allem anderen.

## Arten

- **Prüfung** (angezeigt als „Nur lesend“): liest das System und berichtet. Sie kann nichts ändern.
- **Steuerung** (angezeigt als „Ändert das System“): schlägt auch Änderungen vor, etwa eine Firewall-Regel oder eine Kernel-Einstellung. Ein Steuerungs-Plugin ist immer auch eine Prüfung.

Jedes Plugin hat außerdem eine Herkunft, die auf seiner Karte steht: Offiziell, Community oder Lokal.

## Die 32 offiziellen Plugins

Die vollständige Liste mit dem, was jedes liest und ändert, steht im [Plugin-Katalog](/de/reference/plugins/). Nach Bereichen:

- **Netzwerk:** Sicheres DNS (`net.dns`), Firewall (`net.firewall`), Offene Ports, mit nmap betrachtet (`net.exposure`), Sichere Zeit (NTS) (`net.nts`), VPN und Kill Switch (`net.vpn`), WLAN-Datenschutz (`net.wifi`).
- **Apps:** Flatpak-Netzwerkzugriff (`apps.flatpak-network`), Flatpak-Berechtigungen (`apps.flatpak-perms`).
- **Systemhärtung:** Härtung (`system.hardening`), Kernel-Härtung (`system.sysctl`), Kernel-Module (`system.modules`), Temporäre Einhängepunkte (`system.mounts`), Core Dumps (`system.coredump`).
- **Systemzustand:** Systemzustand (`system.posture`), Offene Ports (`system.ports`), Konten (`system.accounts`), SSH-Server (`system.ssh`), Bildschirmsperre (`system.session-lock`), Firmware (`system.firmware`), Automatische Updates (`system.updates`).
- **Audits und Assistenten:** Sicherheitsaudit mit Lynis (`system.audit`), Prüfung des Sicherheitsprofils mit OpenSCAP (`system.openscap`), KI-Assistenten (`system.assistant`).
- **Endgerät:** Virenschutz (`endpoint.av`), Dateiintegrität (`endpoint.integrity`), Notfallmodus (`endpoint.isolate`), Persistenz (`endpoint.persistence`), Rootkit-Scan (`endpoint.rootkit`).
- **Geräte und Datenschutz:** USB-Schutz (`device.usb`), Kamera und Mikrofon (`privacy.camera-mic`), Telemetrie (`privacy.telemetry`).
- **Schwachstellen:** Bekannte Schwachstellen (`vuln.cves`).

Einige Plugins verwenden externe Werkzeuge, die Sie selbst installieren: ClamAV und YARA, rkhunter und chkrootkit, nmap, Lynis, OpenSCAP, USBGuard, chrony. IbexWall liefert sie nicht mit.

## Ein Plugin ein- oder ausschalten

Öffnen Sie **Plugins**. Jedes Plugin zeigt Ein oder Aus, und ein Detailbereich listet seine offenen Befunde und was es tun darf. Manche Plugins sind anfangs eingeschaltet, etwa Systemzustand, Härtung und Kernel-Härtung. Andere sind anfangs aus, etwa Sicheres DNS, Firewall und Virenschutz, weil sie Dinge ändern oder Scans ausführen.

Auf der Kommandozeile:

```sh
ibexctl plugins list
ibexctl plugins info net.dns
ibexctl plugins enable net.dns
ibexctl plugins disable net.dns
```

Ein- und Ausschalten fragt nach einem Administratorpasswort. Ein Plugin, das das System nicht verwenden kann, zeigt „Mit diesem System nicht kompatibel“, und ein von einer Verwaltungsrichtlinie gesteuertes Plugin zeigt „Von Ihrer Organisation festgelegt“.

## Was die Berechtigungen bedeuten

Jedes Plugin erklärt in einem Manifest, was es tun darf. Der Detailbereich zeigt das in einfachen Sätzen:

- **Das System lesen; es kann nichts ändern:** Das Plugin hat keine Schreibrechte.
- **Dateien unter ... ändern:** die Ordner, in die es schreiben darf, etwa `/etc/ibexwall/dns`.
- **Dienste steuern:** die systemd-Units, die es starten, stoppen oder neu starten darf.
- **Kernel-Parameter setzen:** die sysctl-Schlüssel, die es setzen darf.
- **Programme ausführen:** die festen Befehle, die es ausführen darf, ohne Shell.
- **Firewall-Regeln mit eigenem Präfix hinzufügen:** Regeln in der Tabelle von IbexWall, deren Namen mit dem Präfix des Plugins beginnen.

Der Kern prüft jede vorgeschlagene Änderung gegen diese Erklärung, beim Planen und erneut beim Anwenden. Eine Operation außerhalb davon wird abgelehnt.

## Sandbox und Signaturen

Offizielle Plugins sind ein einziges signiertes Programm, das systemd einmal je Plugin startet. Jedes läuft in einer eigenen abgeschotteten Unit: ein dynamischer Benutzer, ein schreibgeschütztes System, nur die Capabilities, die sein Manifest nennt, und kein Netzwerk, sofern nicht deklariert. Unter AppArmor oder SELinux sind die Plugins zusätzlich eingeschränkt.

Jedes Manifest ist signiert. Der Daemon wird mit dem öffentlichen Release-Schlüssel gebaut und lehnt ein Manifest ab, das sich nicht verifizieren lässt, sodass ein installiertes Paket genau die mitgelieferten Plugins ausführt. Einem lokalen Plugin, das Sie selbst hinzufügen, wird nur durch einen ausdrücklichen Schritt vertraut, und es trägt die Kennzeichnung Lokal.
