---
title: "Konformität"
description: "Berichten Sie, welche technischen Kontrollen eines Rahmens dieser Rechner erfüllt, welche nicht und welche eine Person erfordern."
sidebar:
  order: 2
---

Der Bildschirm **Konformität** beantwortet pro Rahmen eine Frage: Welche seiner technischen Kontrollen erfüllt dieser Rechner gerade, welche nicht und welche kann Software nicht entscheiden.

Konformität bedeutet, dass die zugeordneten technischen Kontrollen auf diesem Rechner gelten. Sie ist nie eine Zertifizierung. Eine Zertifizierung entsteht durch ein unabhängiges Audit, das auch Prozesse, Menschen und einen Geltungsbereich umfasst, die kein Programm auf einem einzelnen Computer sehen kann. Jeder Bildschirm und jeder Export sagt das.

## Zustände der Kontrollen

Jede Kontrolle eines Rahmens befindet sich in einem von sechs Zuständen:

- **Konform:** Jede erforderliche Prüfung wurde bestanden und ist aktuell.
- **Nicht konform:** Mindestens eine erforderliche Prüfung ist fehlgeschlagen.
- **Nicht bewertet:** Eine erforderliche Prüfung fehlt, ist veraltet oder unbekannt. Das gilt nie als bestanden.
- **Bestätigung erforderlich:** Die Kontrolle ist organisatorisch, daher kann Software sie nicht entscheiden. Eine Person hält eine Erklärung, eine verantwortliche Person und ein Ablaufdatum fest.
- **Nicht anwendbar:** Jede erforderliche Prüfung sagt das.
- **Mit Ausnahme:** Ein Risiko, das eine namentlich genannte verantwortliche Person akzeptiert hat, mit Ablaufdatum. Es wird getrennt angezeigt und nie als konform gezählt. Eine abgelaufene Ausnahme fällt auf den tatsächlichen Zustand zurück.

Ein Rahmen zeigt die Anzahl je Zustand, nie einen einzelnen Prozentwert, der die Gruppen „Nicht bewertet“ und „Bestätigung erforderlich“ verbirgt.

## So funktioniert es

Ein Profil ordnet einen Rahmen den Prüfungen zu, die das Produkt ohnehin ausführt. Der Kern wertet die gespeicherten Prüfergebnisse anhand des Profils, der Bestätigungen und der Ausnahmen aus. Er löst keine neue Wirkung auf dem System aus: Eine fehlgeschlagene Kontrolle verweist nur auf den Plan des zuständigen Plugins, und dieser Plan durchläuft die normale Prüfung, den Snapshot, die Genehmigung und das Rückgängigmachen.

Unbekannt gilt nie als bestanden. Eine Prüfung, die nicht lief, ihre Eingabe nicht lesen konnte oder älter ist als die Aktualitätsgrenze, macht ihre Kontrolle „Nicht bewertet“. Lizenzierte Texte werden nie kopiert: Jede Kontrolle hat eine eigene Formulierung von IbexWall, die Referenznummer, eine URL und das Datum des Abrufs.

## Die Rahmen der ersten Version

Jeder Rahmen ist mit seinen ehrlich benannten Grenzen auf der Projektseite unter [ibexwall.com/compliance](https://ibexwall.com/compliance/) beschrieben.

- **IbexWall Baseline** ist der vom Projekt selbst empfohlene Satz, der direkt den Prüfungen zugeordnet ist. Ohne lizenzierten Text und die Vorgabe, die die Anwendung zuerst zeigt.
- **LGPD (Lei 13.709/2018)** ordnet Artikel 46 zusammen mit Art. 6 VII und Art. 49 zu. Das Gesetz nennt keine technische Kontrolle, daher ist diese Zuordnung die klar benannte Auslegung von IbexWall.
- **CMN 4.893/2021**, geändert durch CMN 5.274/2025, ordnet Artikel 3 Absatz 2 zu, der durch die Änderung auf 14 Punkte erweitert wurde. Neun Punkte sind automatisiert; die anderen fünf sind organisatorisch und tragen eine Bestätigungskontrolle.
- **NIST SP 800-53 Rev. 5** und **NIST SP 800-171 Rev. 3** ordnen die Teilmenge zu, die den Host betrifft. Beide sind öffentlich, und NIST veröffentlicht die Kataloge in OSCAL.
- **ISO/IEC 27001:2022** ordnet die Kontrollen des Themas 8 aus Anhang A zu, die ein Host nachweisen kann, nur nach Nummer und Titel.

CIS Benchmarks werden nicht nativ zugeordnet: Die Zertifizierungsseite des CIS besagt, dass ein Produkt, das ein Benchmark einbindet, vor jedem Verkauf, Vertrieb oder jeder Vermarktung eine CIS-Zertifizierung benötigt. Die OpenSCAP-Inhalte der Distribution können Sie weiterhin nach eigener Entscheidung ausführen. DISA STIG, ANSSI-BP-028 und andere OpenSCAP-Inhalte erreichen Sie über `system.openscap`; IbexWall ordnet sie nicht selbst zu.

## Bestätigung und Ausnahmen

Organisatorische Kontrollen erfordern eine Person. Halten Sie an der Kontrolle eine Erklärung, eine verantwortliche Person und ein Ablaufdatum fest. Der Zustand wird „Konform“, solange die Bestätigung gültig ist, und kehrt zu „Bestätigung erforderlich“ zurück, wenn sie abläuft.

Eine Ausnahme hält ein akzeptiertes Risiko mit verantwortlicher Person und Ablaufdatum fest. Sie wird getrennt angezeigt und nie als konform gezählt.

## Export

Auf der Kommandozeile schreibt `ibexctl compliance export "IbexWall Baseline"` einen signierten Bericht; `--format csv` und `--format oscal` liefern dieselben Nachweise als CSV und als OSCAL Assessment Results. Der signierte Bericht enthält das Datum, die Profilversion, den Zustand jeder Kontrolle, die Rohergebnisse der Prüfungen, die Bestätigungen und den Kopf der Audit-Kette und ist mit einem Geräteschlüssel versiegelt, sodass eine manipulierte Kopie die Verifikation nicht besteht.

## Die Kommandozeile

```sh
ibexctl compliance list
ibexctl compliance show "IbexWall Baseline"
ibexctl compliance export "IbexWall Baseline"
```

Profile sind YAML-Dateien unter `/usr/lib/ibexwall/profiles`; Dateien eines Betreibers in `/etc/ibexwall/profiles` überdecken die mitgelieferten gleichen Namens.
