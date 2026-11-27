---
title: "Pläne und Rückgängigmachen"
description: "Wie IbexWall jede Änderung plant, anwendet, bestätigt und rückgängig macht."
sidebar:
  order: 1
---

Jede Änderung, die IbexWall vornimmt, durchläuft dieselben Schritte. So können Sie eine Einstellung ausprobieren, ohne befürchten zu müssen, daran festzuhängen.

## Wiederherstellungspunkte

Ein Wiederherstellungspunkt ist ein Name, den Sie dem aktuellen Zustand geben: Alles, was IbexWall danach ändert, lässt sich in einem Zug rückgängig machen, die neueste Änderung zuerst. Erstellen Sie einen, bevor Sie etwas Großes versuchen, mit `ibexctl restore-point create NAME`, und kehren Sie mit `ibexctl restore-point go NAME` zurück (die Anwendung hat dieselbe Karte im Verlauf). Beim Zurückkehren wird vorher angezeigt, welche Änderungen rückgängig gemacht werden. Ein Fehler auf halbem Weg hält an und nennt die Änderung, der Rest bleibt für einen neuen Versuch.

## Die Schritte

1. **Planen.** Ein Plugin beschreibt eine Änderung, und der Kern macht daraus einen Plan: die genauen Dateien, systemd-Units, Kernel-Einstellungen oder Firewall-Regeln, eine Vorschau der Unterschiede und was beeinträchtigt werden könnte. Ein Plan ändert nichts. Auf der Kommandozeile ist das `ibexctl plan`, und die Anwendung zeigt ihn als ersten Schritt, Prüfen, im Prüfbereich.
2. **Snapshot.** Vor dem Anwenden speichert der Kern, was die Änderung gleich berühren wird. Die Bildschirme nennen das einen Wiederherstellungspunkt.
3. **Genehmigung.** Sie genehmigen den Plan. Das Anwenden erfordert Administratorrechte, daher fragt der Desktop nach Ihrem Passwort.
4. **Anwenden.** Nur der Kern, der als root laufende Daemon, wendet die Änderung an. Plugins tun das nie.
5. **Bestätigung.** Manche Änderungen könnten Ihr Netzwerk unterbrechen, etwa eine Firewall-Regel, Sicheres DNS oder der Notfallmodus. Bei diesen wartet IbexWall auf Ihre Bestätigung. Das Standardfenster beträgt 60 Sekunden, und der Bildschirm zeigt die verbleibenden Sekunden. Bestätigen Sie nicht, wird die Änderung von selbst rückgängig gemacht.

Auf der Kommandozeile beendet sich eine Änderung, die auf Bestätigung wartet, mit Code 5 und gibt den Befehl zum Behalten aus:

```sh
ibexctl confirm TRANSACTION_ID
```

Mit `ibexctl apply PLAN_ID --confirm-timeout SECONDS` können Sie ein anderes Fenster wählen.

## Verlauf

Der **Verlauf** listet jede Änderung, wer sie genehmigt hat, und ihr Ergebnis auf:

- Angewendet und behalten.
- Rückgängig gemacht.
- Wartet auf Bestätigung.
- Fehlgeschlagen (rückgängig gemacht).

Jeder Eintrag hat eine Schaltfläche **Diese Änderung rückgängig machen**. Auf der Kommandozeile listet `ibexctl history` die Transaktionen auf, und `ibexctl rollback TRANSACTION_ID` macht eine rückgängig.

## Was ein Rückgängigmachen wiederherstellt

Ein Rückgängigmachen stellt wieder her, was der Snapshot enthielt, also das, was diese Änderung berührt hat: Dateien und Drop-ins, Units, Kernel-Einstellungen, Modulsperren, Browser-Richtlinien und die Firewall-Regeln von IbexWall. Mehrere Änderungen werden von der neuesten zur ältesten zurückgenommen.

Der Snapshot enthält nur, was IbexWall geändert hat, daher kann ein Rückgängigmachen nicht auf eine Datei oder Tabelle gerichtet werden, die Ihrer Distribution oder einem anderen Programm gehört.

IbexWall erholt sich auch von selbst. Wird der Daemon mitten im Anwenden beendet, nimmt der nächste Start die Transaktion zurück. Scheitert eine Änderung auf halbem Weg, wird sie rückgängig gemacht.

## Was sich nicht wiederherstellen lässt

Nicht alles lässt sich rückgängig machen, und IbexWall sagt das, bevor Sie anwenden.

- Manche Änderungen lassen sich erst nach einem Neustart rückgängig machen. Das Verbot, einen anderen Kernel zu laden, ist eine davon: Der Plan warnt „Dies lässt sich erst nach einem Neustart des Computers rückgängig machen.“
- Änderungen, die sich gar nicht rückgängig machen lassen, tragen eine Warnung und brauchen eine zusätzliche Zustimmung. Sie sind vom Versprechen ausgenommen, dass alles umkehrbar ist, und der KI-Assistent kann sie nie vorschlagen.
- Was Sie außerhalb von IbexWall tun, etwa selbst ein Paket installieren, steht in keinem Snapshot.

## Die Audit-Kette

IbexWall führt ein Audit-Protokoll der Änderungen, in dem jeder Eintrag einen Hash des vorherigen enthält. Wird eine Zeile entfernt oder bearbeitet, bricht die Kette. Prüfen Sie sie mit:

```sh
ibexctl audit verify
```

Der Befehl gibt `audit chain valid (N entries)` aus oder sagt, wo die Kette gebrochen ist. Jeder Eintrag nennt, wer gehandelt hat (Ihr Benutzer, der Client eines Assistenten oder IbexWall selbst), die Prüfsumme des Plans und das Ergebnis.

:::caution
Die Kette erkennt Manipulationen; sie verhindert sie nicht. Wer root auf Ihrem Rechner hat, kann das Protokoll trotzdem abschneiden. Siehe [Sicherheitsmodell](/de/concepts/security-model/).
:::
