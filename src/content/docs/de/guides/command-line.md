---
title: "Die Kommandozeile"
description: "Prüfen, planen, anwenden und Änderungen rückgängig machen mit ibexctl im Terminal."
sidebar:
  order: 5
---

`ibexctl` ist die Kommandozeile von IbexWall. Sie tut, was das Fenster tut, über denselben Daemon und dieselben polkit-Prüfungen, daher braucht eine Änderung weiterhin einen Plan und die Genehmigung eines Administrators. Sie ist im Paket `ibexwall` enthalten.

Fügen Sie einem beliebigen Befehl `--json` hinzu, um eine maschinenlesbare Ausgabe zu erhalten:

```sh
ibexctl --json status
```

## Status und Prüfungen

```sh
ibexctl status
ibexctl check
ibexctl check system.posture
ibexctl findings
ibexctl findings --plugin net.dns
```

`status` gibt die Version des Daemons, die Distribution, den Kernel und etwaige Einschränkungen aus. `check` führt die Prüfungen aller eingeschalteten Plugins oder eines einzelnen aus und listet die Befunde auf. `findings` listet das zuletzt Gefundene auf, ohne etwas auszuführen.

## Plugins

```sh
ibexctl plugins list
ibexctl plugins info system.hardening
ibexctl plugins enable net.dns
ibexctl plugins disable net.dns
```

Die IDs finden Sie unter [Plugins](/de/concepts/plugins/).

## Planen, anwenden, bestätigen, rückgängig machen

```sh
ibexctl plan net.firewall --set allow=8080/tcp
ibexctl apply PLAN_ID
ibexctl apply PLAN_ID --confirm-timeout 90
ibexctl confirm TRANSACTION_ID
ibexctl history
ibexctl rollback TRANSACTION_ID
```

`plan` erstellt eine Vorschau und gibt eine Plan-ID aus; `--set KEY=VALUE` übergibt dem Plugin eine Einstellung, und `--set-file KEY=PATH` liest eine Einstellung aus einer Textdatei (bis 64 KiB). Wenn eine Änderung das Netzwerk unterbrechen könnte, endet `apply` mit „applied; awaiting confirmation“ und Exit-Code 5: Führen Sie `ibexctl confirm` aus, um sie zu behalten, oder warten Sie, bis sie rückgängig gemacht wird. Siehe [Pläne und Rückgängigmachen](/de/concepts/plans-and-rollback/).

```sh
ibexctl audit verify
ibexctl events
ibexctl events --follow
```

`audit verify` prüft die Audit-Kette. `events` zeigt aktuelle Ereignisse, und `--follow` gibt neue fortlaufend aus.

## Firewall und Apps

```sh
ibexctl firewall status
ibexctl firewall allow service:http --yes
ibexctl firewall deny 8080/tcp
ibexctl firewall profile travel
ibexctl apps list
ibexctl apps info APP_KEY
ibexctl apps default ask
ibexctl apps set APP_KEY block
ibexctl prompts list
ibexctl prompts answer ID allow --scope always
```

Die Firewall-Befehle zeigen den Plan, sofern Sie nicht `--yes` hinzufügen. Profile benötigen firewalld. Siehe [Firewall und Apps](/de/guides/firewall-and-apps/).

## Assistenten

```sh
ibexctl mcp config claude-code --with-proposals
ibexctl mcp token --name "work laptop" --preset plan --expires 2027-01-31
ibexctl proposals list --status pending
ibexctl proposals show ID
ibexctl proposals approve ID
ibexctl proposals reject ID
```

`mcp config` akzeptiert `claude-code`, `opencode` oder `vscode`. Siehe [Eine KI verbinden](/de/guides/connect-an-ai/).

## Exit-Codes

- `0`: erledigt.
- `1`: ein Fehler. Wenn der Daemon nicht erreichbar ist, nennt die Meldung den Socket.
- `2`: falsche Verwendung.
- `3`: Berechtigung verweigert.
- `4`: durch eine Verwaltungsrichtlinie gesperrt.
- `5`: angewendet und wartet auf Ihre Bestätigung.
- `10`: `check` hat etwas gefunden.

Mit Code 10 lässt sich `ibexctl check` in einem Skript verwenden, das fehlschlagen soll, wenn eine Prüfung fehlschlägt.

## Die Terminal-Oberfläche

```sh
ibexctl tui
```

Damit öffnet sich eine interaktive Oberfläche im Terminal. Sie spricht mit demselben Daemon und funktioniert daher über SSH oder ohne Desktop.
