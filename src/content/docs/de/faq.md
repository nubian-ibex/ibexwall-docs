---
title: "Häufige Fragen"
description: "Kurze Antworten darauf, was IbexWall tut, was es speichert und wie es sich verhält."
sidebar:
  order: 20
---

## Sendet IbexWall Daten irgendwohin?

Nein. Es gibt keine Telemetrie, kein Konto und keine Analyse. Nur wenn Sie es verlangen, verlässt etwas den Rechner, etwa eine verschlüsselte DNS-Abfrage oder das Herunterladen einer Sperrliste. Siehe [Datenschutz](/de/concepts/privacy/).

## Kann es mein System beschädigen?

Jede Sicherheitseinstellung kann etwas beeinträchtigen, und IbexWall sagt vor dem Anwenden, was. Jede Änderung erstellt zuerst einen Snapshot und kann im Verlauf rückgängig gemacht werden. Änderungen, die Ihr Netzwerk unterbrechen könnten, werden von selbst zurückgenommen, wenn Sie sie nicht bestätigen. Siehe [Pläne und Rückgängigmachen](/de/concepts/plans-and-rollback/).

## Ersetzt es meine Firewall?

Nein. Läuft firewalld oder ufw, bittet IbexWall dieses Werkzeug, die Änderung vorzunehmen. Ist keines vorhanden, kann es einen Basisschutz in seiner eigenen nftables-Tabelle anbieten. Es bearbeitet nie die Dateien Ihrer Distribution oder die Tabellen eines anderen Programms.

## Brauche ich die Kommandozeile?

Nein. Das Fenster kann alles. `ibexctl` gibt es für alle, die lieber ein Terminal oder Skripte verwenden.

## Welche Distributionen funktionieren?

Fedora, Ubuntu 24.04 und 26.04, Debian und Arch Linux. Siehe [Installieren](/de/getting-started/install/).

## Was bedeutet die Wertung?

Es ist eine Zahl von 100: das Gewicht der bestandenen Prüfungen, geteilt durch das Gewicht der Prüfungen, die auf Ihren Computer zutreffen. Prüfungen, die nicht bewertet werden können, zählen weder dafür noch dagegen. Siehe [Erster Start](/de/getting-started/first-run/).

## Warum zeigt meine Wertung nicht bewertete Prüfungen?

Entweder ist das zugehörige Plugin ausgeschaltet, oder Ihr System liefert IbexWall die Information nicht. Mehr eingeschaltete Plugins bewerten mehr. Siehe [Plugins](/de/concepts/plugins/).

## Ist es sicher, einen KI-Assistenten verbinden zu lassen?

Ein Assistent kann Ihren Status lesen und, wenn Sie es erlauben, Änderungen vorschlagen. Er kann nichts anwenden, genehmigen oder rückgängig machen, und Sie genehmigen den Plan selbst, nicht die Worte des Assistenten. Was die Berechtigungen erlauben, geht dennoch an das Modell, das Sie verbunden haben. Siehe [Eine KI verbinden](/de/guides/connect-an-ai/).

## Was passiert, wenn der Daemon abstürzt?

Das Netzwerk funktioniert weiter, weil IbexWall offen ausfällt. Beim nächsten Start wird eine Änderung, die gerade angewendet wurde, zurückgenommen.

## Schützt es mich vor einem Angreifer mit root?

Nein. Ein Angreifer mit root kann IbexWall deaktivieren. Siehe [Sicherheitsmodell](/de/concepts/security-model/).

## Welche Sprachen spricht die Anwendung?

Englisch, Portugiesisch (Brasilien), Spanisch, Französisch und Deutsch. Sie folgt der Systemsprache, sofern Sie in den Einstellungen keine andere wählen. Wie Sie eine weitere hinzufügen, steht unter [Übersetzen](/de/contributing/translating/).

## Funktioniert es offline?

Die Prüfungen ja. Sicheres DNS, Aktualisierungen der Sperrlisten und alles, was nach außen zugreift, braucht eine Verbindung, und das Plugin für bekannte Schwachstellen arbeitet aus dem eigenen Cache des Paketmanagers.

## Bleiben meine Änderungen bei einem Upgrade erhalten?

Ja. Bereits vorgenommene Änderungen, Ihr Verlauf und Ihre Firewall bleiben. Siehe [Installieren](/de/getting-started/install/).

## Was passiert mit meinen Daten, wenn ich deinstalliere?

Sie bleiben, bis Sie sie endgültig löschen. Siehe [Deinstallieren](/de/guides/uninstall/).

## Ist es kostenlos?

Ja. IbexWall ist freie und quelloffene Software unter der Lizenz GPL-3.0-or-later. Der Code steht unter [github.com/nubian-ibex/ibexwall](https://github.com/nubian-ibex/ibexwall).
