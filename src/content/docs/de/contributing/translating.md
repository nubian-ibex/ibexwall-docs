---
title: "Übersetzen"
description: "Fügen Sie IbexWall eine Sprache hinzu oder verbessern Sie eine vorhandene; Codeänderungen sind nicht nötig."
sidebar:
  order: 2
---

Englisch ist die Ausgangs- und Ersatzsprache. IbexWall wird mit Englisch, Portugiesisch (Brasilien), Spanisch, Französisch und Deutsch ausgeliefert. Es startet in der Sprache, die Ihr System verlangt (aus `LANG` oder der ersten ausgelieferten Sprache der Sitzung), sofern Sie nicht in den Einstellungen eine wählen.

Eine Sprache ist eine Sammlung von Textdateien und eine Zeile in einer Liste. Sie müssen keinen Code schreiben, um eine hinzuzufügen, abgesehen von zwei kleinen, unten beschriebenen Zweigen für Benachrichtigungen.

## Eine Sprache hinzufügen

Alle Pfade liegen im [Anwendungs-Repository](https://github.com/nubian-ibex/ibexwall).

1. Wählen Sie das Sprachkürzel, zum Beispiel `it`, `ja` oder `pt-PT`. Fügen Sie es zu `LOCALES` in `crates/ibexwall-proto/src/names.rs` hinzu.
2. Kopieren Sie `ui/locales/en/ui.ftl` nach `ui/locales/TAG/ui.ftl` und übersetzen Sie die Datei.
3. Für jedes Plugin, das `plugins/ID/locales/en.ftl` hat, kopieren Sie diese nach `plugins/ID/locales/TAG.ftl` und übersetzen Sie sie.
4. Fügen Sie in jeder `plugins/ID/plugin.toml` unter `[name]` und unter `[description]` `TAG = "..."` hinzu. Führen Sie dann `cargo xtask devkey` aus, um die Manifeste neu zu signieren.
5. Fügen Sie in `catalog/hardening.json` bei jedem Eintrag `TAG` zu `title`, `summary` und `breaks` hinzu.
6. Prüfen Sie Ihre Arbeit:

   ```sh
   node scripts/check-locales.mjs TAG
   cargo nextest run -p ibexwall-proto
   ```

   Beide listen auf, was fehlt.

Die Anwendung findet eine Sprache anhand des Ordnernamens unter `ui/locales`, und die Sprachauswahl zeigt jede Sprache unter ihrem eigenen Namen.

Das Menü im Systembereich und die Benachrichtigungen des Sitzungsagenten stehen in `ui/src-tauri/src/lib.rs` und `crates/ibexwall-agent/src/main.rs`. Fügen Sie in beiden einen Zweig für Ihre Sprache hinzu.

Um eine vorhandene Sprache zu verbessern, bearbeiten Sie ihre Dateien an denselben Stellen und führen Sie dieselben Prüfungen aus.

## Regeln für den Text

Textdateien verwenden das Fluent-Format. Befolgen Sie diese Regeln, dann bleibt der Prüfer ruhig.

- Behalten Sie jede `{ $variable }` bei. Sie dürfen sie im Satz verschieben.
- Eine Auswahl wie `{ $n -> [one] ... *[other] ... }` muss jede Variante in eine eigene Zeile setzen. Andernfalls verwirft Fluent die ganze Meldung kommentarlos. Der Prüfer meldet das.
- Übersetzen Sie keine Produktnamen, Befehle, Dateipfade, Unit-Namen oder irgendetwas in Backticks.
- Verwenden Sie weder Geviertstrich noch Halbgeviertstrich. Verwenden Sie ein Komma, einen Doppelpunkt oder zwei Sätze.
- Verwenden Sie überall dasselbe Wort für denselben Begriff (Firewall, Snapshot, Härtung). Das Glossar jeder Sprache ist die Wahl, die in ihrer `ui.ftl` schon getroffen wurde; lesen Sie sie, bevor Sie beginnen.
- Halten Sie den Ton ruhig, klar und kurz. Sagen Sie, was geschieht und was die Person tun kann.

## Einreichen

Reichen Sie Ihre Arbeit als Pull Request ein. Jeder Commit braucht ein Sign-off (`git commit -s`); siehe [Mitwirken](/de/contributing/). Wenn Sie sich bei einem Begriff unsicher sind, eröffnen Sie den Pull Request trotzdem und fragen Sie dort.
