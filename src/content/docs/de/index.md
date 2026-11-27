---
title: "IbexWall-Dokumentation"
description: "Wie Sie IbexWall, ein kostenloses Sicherheitszentrum für Linux-Desktops, installieren, verwenden und verstehen."
sidebar:
  order: 1
---

IbexWall ist ein freies und quelloffenes (GPL-3.0-or-later) Sicherheitszentrum für Linux-Desktops. Es zeigt mit einer Wertung von 100 und einer Liste von Prüfungen, wie sicher Ihr Computer ist, erklärt in einfachen Worten, was zu beheben ist, und behebt es mit Änderungen, die Sie zuerst prüfen und rückgängig machen können.

Nichts wird ohne einen Plan geändert, den Sie lesen können. Jede Änderung erstellt vor dem Anwenden einen Snapshot, und Sie können sie im Verlauf rückgängig machen. IbexWall hat keine Telemetrie, keine Konten und keine Analyse.

:::note
Version 1.0 wird vorbereitet, und es gibt noch keine öffentliche Veröffentlichung. Diese Seiten beschreiben, wie Version 1.0 funktionieren soll. Die Pakete werden mit jedem Release auf der [Releases-Seite bei GitHub](https://github.com/nubian-ibex/ibexwall/releases) veröffentlicht.
:::

## Für wen diese Seiten sind

Die Anleitungen richten sich an Menschen, die einen Linux-Desktop nutzen und schützen möchten, ob sie die Kommandozeile kennen oder nicht. Die Konzeptseiten erklären, wie IbexWall Änderungen vornimmt und warum es so gebaut ist, für alle, die wissen möchten, was auf ihrem Rechner als root läuft. Die Seiten zum Mitwirken richten sich an alle, die IbexWall übersetzen oder verbessern möchten.

IbexWall läuft unter Fedora, Ubuntu 24.04 und 26.04, Debian und Arch Linux. Jede davon wurde in virtuellen Maschinen getestet.

## Wohin als Nächstes

### Erste Schritte

- [IbexWall installieren](/de/getting-started/install/): die Pakete, die Installation auf jeder Distribution, Upgrades.
- [Erster Start](/de/getting-started/first-run/): die Wertung, der Bildschirm Übersicht und Ihre erste Änderung.

### Konzepte

- [Pläne und Rückgängigmachen](/de/concepts/plans-and-rollback/): wie eine Änderung geplant, angewendet, bestätigt und rückgängig gemacht wird.
- [Plugins](/de/concepts/plugins/): was jede Schutzfunktion ist und was sie tun darf.
- [Datenschutz](/de/concepts/privacy/): was IbexWall speichert, wo, und wie Sie das prüfen.
- [Sicherheitsmodell](/de/concepts/security-model/): wer was tun darf und wovor IbexWall nicht schützt.

### Anleitungen

- [Härtung](/de/guides/hardening/): 26 Einstellungen für Kernel, Netzwerk, Dateisystem und Module.
- [Firewall und Apps](/de/guides/firewall-and-apps/): wer diesen Computer erreichen darf und welche Programme das Netzwerk nutzen dürfen.
- [Sicheres DNS](/de/guides/secure-dns/): verschlüsselte Abfragen, Blockieren und Split DNS.
- [Eine KI verbinden](/de/guides/connect-an-ai/): einen Assistenten Ihren Status lesen und Änderungen vorschlagen lassen.
- [Die Kommandozeile](/de/guides/command-line/): `ibexctl` nach Aufgaben.
- [Fehlerbehebung](/de/guides/troubleshooting/): wenn etwas nicht funktioniert.
- [Deinstallieren](/de/guides/uninstall/): was rückgängig gemacht wird und was bleibt.

### Mehr

- [Häufige Fragen](/de/faq/)
- [Mitwirken](/de/contributing/): bauen, testen und Änderungen einreichen.
- [Übersetzen](/de/contributing/translating/): eine Sprache hinzufügen oder verbessern.

Der Quellcode steht unter [github.com/nubian-ibex/ibexwall](https://github.com/nubian-ibex/ibexwall), die Projektseite ist [ibexwall.com](https://ibexwall.com).
