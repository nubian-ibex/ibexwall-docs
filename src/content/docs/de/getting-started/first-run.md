---
title: "Erster Start"
description: "Öffnen Sie IbexWall, lesen Sie die Wertung und nehmen Sie Ihre erste Änderung sicher vor."
sidebar:
  order: 2
---

## Die Anwendung öffnen

Starten Sie **IbexWall** aus dem Anwendungsmenü. Das Fenster zeigt eine Seitenleiste mit Übersicht, Plugins, Systemzustand, Verlauf und Einstellungen sowie den Bildschirmen für Sicheres DNS, Apps und Netzwerk, Firewall, Härtung, den KI-Assistenten und Eine KI verbinden. Die Zeile unten in der Seitenleiste bleibt sichtbar und nennt den Zustand des Dienstes: „Schutz aktiv“, wenn der Systemzustand gut ist, „Dienst läuft“, wenn er es noch nicht ist, und so weiter bis „Der Dienst antwortet nicht“.

Beim ersten Öffnen erklärt eine kurze Begrüßung, wie die Passwortabfrage funktioniert, führt eine erste Prüfung durch, bietet an, die empfohlenen Schutzfunktionen mit einem Passwort einzuschalten, listet die Programme auf, die einige Schutzfunktionen noch benötigen (mit dem Befehl zu ihrer Installation), und erwähnt, was sich auf einem zentral verwalteten Computer ändert. In den Einstellungen können Sie sie erneut anzeigen.

Wenn das Fenster meldet, dass es den IbexWall-Dienst nicht erreichen kann, geht nichts verloren: Ihre Schutzfunktionen arbeiten weiter, das Fenster kann nur ihren Zustand nicht lesen. Siehe [Fehlerbehebung](/de/guides/troubleshooting/).

## Die Wertung

Die Übersicht beginnt mit „Prüfen wir Ihren Computer“, bis eine Prüfung durchgeführt wurde. Klicken Sie auf **Jetzt prüfen**. Die Prüfung liest Ihr System nur und ändert nichts.

Die Wertung ist eine Zahl von 100. Jede Prüfung hat ein Gewicht, das von ihrem Schweregrad abhängt (Info, Niedrig, Mittel, Hoch oder Kritisch). Die Wertung ist die Summe der Gewichte der bestandenen Prüfungen, geteilt durch die Gewichte der Prüfungen, die auf diesem Computer zutreffen.

Unter der Wertung fassen Karten die Ergebnisse zusammen: Sicherer Start, Verschlüsselte Festplatte, Firewall, Programmgrenzen, Administratorzugriff, Netzwerkfreigabe sowie Updates und Firmware.

## Nicht bewertet

Eine Prüfung kann **Noch nicht bewertet** oder **Hier nicht zutreffend** sein. Ersteres bedeutet, dass IbexWall sie noch nicht beurteilen kann, zum Beispiel weil das zugehörige Plugin ausgeschaltet ist oder das System die Information nicht liefert. Letzteres bedeutet, dass die Prüfung auf diesem Computer keinen Sinn ergibt.

Beides zählt weder für noch gegen Ihre Wertung. Die Übersicht sagt Ihnen, wie viele Prüfungen nicht bewertet werden können. Sie können weitere Plugins einschalten, um mehr zu bewerten; siehe [Plugins](/de/concepts/plugins/).

## Systemzustand

Öffnen Sie **Systemzustand**, um jede Prüfung zu sehen, was sie bedeutet und wie viel sie zählt. Jede Prüfung zeigt ihren Status (In Ordnung, Achtung, Hier nicht zutreffend oder Noch nicht bewertet), ihren Schweregrad und eine Empfehlung, wenn etwas Aufmerksamkeit braucht. Dieselbe Seite erklärt, wie die Wertung berechnet wird.

## Ihre erste Änderung

Wählen Sie eine kleine Empfehlung mit geringem Risiko. Nehmen Sie zum Beispiel eine Einstellung aus [Härtung](/de/guides/hardening/).

1. **Auswählen.** Markieren Sie die gewünschten Einstellungen oder wählen Sie die Änderung auf ihrem Bildschirm. Eine Leiste unten im Fenster zeigt, wie viele Änderungen bereit sind, zum Beispiel „3 Änderungen bereit“. Noch hat sich nichts geändert.
2. **Prüfen.** Klicken Sie auf **Prüfen und anwenden**. Rechts öffnet sich ein Bereich mit drei nummerierten Schritten: Prüfen, Anwenden und Behalten. Unter Prüfen stehen genau die Dateien, Units oder Firewall-Regeln, die die Änderung berührt, die Vorschau der Unterschiede und „Davon betroffen sein kann“. Vor jeder Änderung wird ein Wiederherstellungspunkt erstellt. Klicken Sie auf **Schließen**, um ohne Änderungen zu verlassen.
3. **Anwenden.** Klicken Sie auf **Anwenden**. Das System fragt über den üblichen Desktop-Dialog nach Ihrem Passwort, weil das Anwenden einen Administrator erfordert.
4. **Behalten.** Wenn die Änderung Ihr Netzwerk betreffen könnte, läuft im Bereich ein Countdown. Klicken Sie auf **Änderungen behalten**, um sie zu behalten. Wenn Sie nichts tun, werden sie automatisch rückgängig gemacht.
5. **Rückgängig machen.** Öffnen Sie den **Verlauf**. Jede Änderung ist mit der Person, die sie genehmigt hat, und dem Ergebnis aufgeführt. Klicken Sie auf **Diese Änderung rückgängig machen**, um den vorherigen Zustand wiederherzustellen.

Sie können dieselben Schritte auf der Kommandozeile ausprobieren. Dieses Beispiel öffnet einen Port auf einem Computer, auf dem bereits firewalld oder ufw läuft:

```sh
ibexctl plan net.firewall --set allow=8080/tcp
ibexctl apply PLAN_ID
ibexctl history
ibexctl rollback TRANSACTION_ID
```

:::tip
Führen Sie nach einer Änderung erneut **Jetzt prüfen** aus. Die Wertung wird aktualisiert und der behobene Befund verschwindet aus der Liste.
:::

Unter [Pläne und Rückgängigmachen](/de/concepts/plans-and-rollback/) steht das vollständige Bild davon, was gespeichert wird und was ein Rückgängigmachen wiederherstellt.
