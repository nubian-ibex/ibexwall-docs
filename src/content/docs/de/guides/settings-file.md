---
title: "Die Einstellungsdatei"
description: "Speichern Sie die eigenen Einstellungen von IbexWall in einer Datei, bewahren Sie sie in einer Sicherung auf und holen Sie sie zurück."
sidebar:
  order: 8
---

IbexWall kann seine eigenen Einstellungen in einer einzigen lesbaren JSON-Datei speichern, für eine Sicherung, eine Neuinstallation oder einen zweiten Computer. Der Import einer Datei ändert den Computer nie: Er schreibt die Einstellungen von IbexWall, und Sie prüfen und wenden danach auf jedem Bildschirm an, wie bei jeder Änderung.

## Was in der Datei steht

- Die von Ihnen gewählten Einstellungen und die des aktiven Profils.
- Welche Plugins eingeschaltet sind.
- Die Namen Ihrer Wiederherstellungspunkte. Sie stehen dort zum Nachlesen: Die zugehörigen Snapshots bleiben auf dem Computer, der sie erstellt hat, und ein Import erzeugt keine Wiederherstellungspunkte.
- Eine Prüfsumme, damit eine abgeschnittene oder bearbeitete Datei abgelehnt wird.

Die Datei enthält keine Zugriffsschlüssel, kein Schlüsselmaterial, keinen Verlauf und keine Snapshots. Die Richtlinie einer Verwaltung und ihre Sperren sind nie Teil davon.

## In der Anwendung

Öffnen Sie die **Einstellungen** und suchen Sie die **Einstellungsdatei** (ab 0.5.1).

- **In Datei speichern** schreibt `ibexwall-state-DATE.json` in Ihr Home-Verzeichnis, nur für Sie lesbar, und zeigt den Pfad. Eine frühere Datei wird nie überschrieben.
- **Datei zum Importieren wählen** zeigt, was die Datei ändern würde. Nichts wird geschrieben, bis Sie **Importieren** wählen. Ihr Desktop fragt möglicherweise nach einem Administratorpasswort.

## Auf der Kommandozeile

Verfügbar ab 0.5.0; vor 0.5.1 ließ die vor dem Import angezeigte Liste einige Unterschiede aus:

```sh
ibexctl export ibexwall-state.json
ibexctl import ibexwall-state.json --dry-run
ibexctl import ibexwall-state.json
```

`import` zeigt immer zuerst die Unterschiede und fragt dann vor dem Schreiben. `--yes` überspringt die Frage.

## Was ein Import schreibt

Der Import ersetzt Ihre Einstellungen und die Profileinstellungen durch die in der Datei, sodass eine Einstellung, die die Datei nicht enthält, verschwindet. Die vor dem Import angezeigte Liste führt sie auf.

Eine von Ihrer Verwaltung gesperrte Einstellung behält den Wert dieses Computers, und die Liste nennt sie. Eine Datei, die eine Verwaltungsrichtlinie enthält, wird abgelehnt, ebenso eine, die ein Plugin nennt, das diese Version von IbexWall nicht hat.
