---
title: "Datenschutz"
description: "IbexWall hat keine Telemetrie; diese Seite sagt, was es speichert, wo, und wie Sie das prüfen können."
sidebar:
  order: 3
---

IbexWall sendet nirgendwohin etwas über Sie. Es gibt keine Konten, keine Analyse und kein Nachhause-Telefonieren. Nur wenn Sie es verlangen, verlässt etwas den Rechner, zum Beispiel eine DNS-Abfrage, die Sie stellen, oder ein Paket-Update, das Sie ausführen.

## Was der Resolver speichert

Wenn Sie Sicheres DNS einschalten, sieht der Resolver jeden Namen, den Ihr Computer abfragt. Er schreibt diese Namen nicht auf. Er führt nur Zähler: von der Liste blockierte Domains, Versuche, andere DoH-Server zu erreichen, verschlüsselt weitergeleitete Abfragen und Fehler beim Upstream. Der Bildschirm Sicheres DNS zeigt sie unter „Seit dem Start des Resolvers“ und meldet „Es werden nur Zahlen gezählt. IbexWall speichert nicht, welche Domains Sie abfragen.“

Der Code wird darauf getestet: Ein Test stellt sicher, dass die Abfrageverarbeitung keine Namen protokolliert.

## Was der Verbindungsmonitor speichert

Apps und Netzwerk zeichnet auf, welches Programm sich wohin verbunden hat und wie oft. Es speichert Anzahlen und Zeiten, nie, was gesendet wurde. Alles Angezeigte bleibt auf diesem Computer.

## Was ein KI-Assistent sieht

Ein von Ihnen verbundener Assistent sieht nur, was seine Berechtigungen erlauben. Namen, Adressen, Netzwerknamen und Home-Verzeichnisse werden durch stabile Pseudonyme ersetzt, bevor die Antwort IbexWall verlässt, und sensible Plugins (etwa das VPN-Plugin) sind für Assistenten standardmäßig geschlossen. Siehe [Eine KI verbinden](/de/guides/connect-an-ai/).

## Wo die Daten liegen

- `/var/lib/ibexwall`: der Zustand von IbexWall, einschließlich Datenbank, Snapshots und Audit-Kette.
- `/etc/ibexwall`: Ihre Einstellungen, etwa die Konfiguration von Sicheres DNS, die Firewall-Einstellungen und `mcp.toml`.
- `/run/ibexwall`: der Steuerungs-Socket, der bei jedem Start neu erstellt wird.
- `/var/lib/ibexwall-mcp`: das eigene Verzeichnis des MCP-Servers.
- `~/.local/state/ibexwall/mcp-audit.jsonl`: das Protokoll dessen, was der Client eines Assistenten getan hat, in Ihrem Home-Verzeichnis.

Beim Deinstallieren bleiben diese erhalten, bis Sie sie endgültig löschen. Siehe [Deinstallieren](/de/guides/uninstall/).

## Was über das Netzwerk geht

Nur das, was Sie eingeschaltet haben:

- Verschlüsselte DNS-Abfragen an den von Ihnen gewählten Anbieter, über TLS, HTTPS oder QUIC.
- Downloads von Sperrlisten für Sicheres DNS, nur über HTTPS.
- Abfragen beim Paketmanager, die manche Plugins stellen, etwa die Update-Prüfung. Das Plugin für bekannte Schwachstellen arbeitet offline aus dem eigenen Cache des Paketmanagers.
- Verbindungen, die Sie zum MCP-Server aufbauen, wenn Sie den Fernzugriff einschalten. Er spricht ausschließlich TLS.

Die Regel dahinter: Nichts verlässt den Rechner unverschlüsselt. Eine Prüfung beim Bauen schlägt fehl, sobald im Produktivcode eine einfache `http://`-Adresse steht oder ein Netzwerk-Listener über die beiden bekannten hinaus existiert: den Resolver auf der Loopback-Adresse `127.0.0.153` und den MCP-Server.

## Wie Sie selbst prüfen

Sie müssen das nicht einfach glauben.

- Der Quellcode steht unter [github.com/nubian-ibex/ibexwall](https://github.com/nubian-ibex/ibexwall). Die Absicherung, die den Build fehlschlagen lässt, ist `xtask/src/egress.rs`.
- Sehen Sie nach, wohin sich Ihr Computer verbindet. Der Bildschirm **Apps und Netzwerk** listet Verbindungen pro Programm auf, und Ihre eigenen Werkzeuge (ein Firewall-Protokoll oder `ss -tp`) zeigen den Rest.
- Führen Sie `ibexctl audit verify` aus, um zu bestätigen, dass die Audit-Kette intakt ist.
- Lesen Sie die Berechtigungen eines Plugins unter **Plugins**. Keinem offiziellen Plugin wird Netzwerkzugriff gewährt.

:::note
Was ein verbundenes KI-Modell mit den erhaltenen Antworten tut, liegt außerhalb von IbexWall. Bevorzugen Sie für alles, was über den Systemzustand hinausgeht, ein lokales Modell.
:::
