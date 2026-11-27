---
title: "Eine KI verbinden"
description: "Lassen Sie einen KI-Assistenten Ihren Sicherheitsstatus lesen und Änderungen vorschlagen, ohne dass er je eine anwenden kann."
sidebar:
  order: 4
---

IbexWall kann über das Model Context Protocol (MCP) mit einem KI-Assistenten sprechen. Der Assistent kann Ihre Wertung und Ihre Befunde lesen und, wenn Sie es erlauben, Ihnen zeigen, was eine Änderung bewirken würde, oder einen Vorschlag hinterlassen. Er kann nichts anwenden, genehmigen oder rückgängig machen. Das können nur Sie, mit Ihrem Passwort.

Dafür wird das Paket `ibexwall-mcp` benötigt.

## Ein Programm verbinden

1. Öffnen Sie **Eine KI verbinden**.
2. Wählen Sie auf den Karten das Programm, das Sie verwenden: Claude Code, OpenCode, VS Code, Cursor oder Gemini CLI. Jede Karte sagt, ob es auch einen Server auf einem anderen Rechner erreichen kann; Gemini CLI kann das nicht, weil seine Einstellungsdatei keine dokumentierte Möglichkeit bietet, den Schlüssel aus der Datei herauszuhalten.
3. Kopieren Sie den angezeigten Text und fügen Sie ihn in die Datei ein, die der Bildschirm für dieses Programm nennt.
4. Legen Sie fest, was es tun darf.

Ohne eine Auswahl kann eine KI nur Ihre Wertung und Ihre Befunde lesen. Die drei Voreinstellungen sind:

- **Nur lesen:** Ihre Wertung, Befunde und aktuelle Ereignisse, sonst nichts.
- **Lesen und planen:** zeigt außerdem, was eine Änderung bewirken würde, ohne sie vorzunehmen.
- **Lesen, planen und Änderungen vorschlagen:** hinterlässt außerdem einen Vorschlag, den Sie genehmigen oder ablehnen.

Der Benutzer, der das Programm ausführt, muss in der Gruppe `ibexwall-assistants` sein und sich danach erneut anmelden:

```sh
sudo usermod -aG ibexwall-assistants $USER
```

Auf der Kommandozeile gibt `ibexctl mcp config claude-code` den Konfigurationsschnipsel und den passenden Abschnitt für `/etc/ibexwall/mcp.toml` aus. Die anderen Namen sind `opencode`, `vscode`, `cursor` und `gemini-cli`. Cursor liest `~/.cursor/mcp.json` (oder `.cursor/mcp.json` in einem Projekt) und Gemini CLI liest `~/.gemini/settings.json`. Mit `--with-proposals` werden Vorschläge eingeschlossen. Die Ausgabe benötigt keinen Daemon und ändert nichts.

## Was ein Assistent sieht

Namen, Adressen, WLAN-Namen und Home-Verzeichnisse werden durch stabile Pseudonyme ersetzt, bevor der Assistent sie sieht. Text von außen, etwa eine Domain oder ein Programmname, wird als ungeprüft markiert, damit er sich nicht als Anweisung ausgeben kann. Sensible Plugins sind standardmäßig geschlossen, und Antworten sind in Größe und Häufigkeit begrenzt.

Alles, was die Berechtigungen erlauben, geht dennoch an das Modell, das Sie verbunden haben. Bevorzugen Sie für alles, was über den Systemzustand hinausgeht, ein lokales Modell.

Jeder Aufruf eines Assistenten wird vor seiner Ausführung in `~/.local/state/ibexwall/mcp-audit.jsonl` geschrieben. Prüfen Sie mit Folgendem, dass keine Zeile entfernt wurde:

```sh
ibexwall-mcp --verify-log
```

## Die Vorschläge prüfen

Vorschläge erscheinen auf dem Bildschirm **KI-Assistent**, markiert mit „Vorgeschlagen von CLIENT (eine KI)“, mit den genauen Operationen, die sich ändern würden. Die eigene Erklärung des Assistenten wird als Text „Von der KI geschrieben, nicht von IbexWall geprüft“ angezeigt, lesen Sie also den Plan und nicht die Worte.

Klicken Sie auf **Genehmigen und anwenden** oder **Ablehnen**. Wenn sich der Plan seit dem Vorschlag geändert hat, wird nichts angewendet, und Sie werden gebeten, ihn erneut vorschlagen zu lassen. Vorschläge verfallen nach einem Tag, und Änderungen, die sich nicht rückgängig machen lassen, werden nie angenommen. Höchstens 20 können warten, davon 8 pro Client.

```sh
ibexctl proposals list
ibexctl proposals show ID
ibexctl proposals approve ID
ibexctl proposals reject ID
```

## Fernzugriff über HTTPS

Standardmäßig aus. Wenn eingeschaltet, kann sich ein Assistent auf einem anderen Computer verbinden, aber nur über TLS und nur mit einem Schlüssel, den Sie erstellen. Es gibt keinen unverschlüsselten Modus.

1. Erstellen Sie unter **Eine KI verbinden** ein Zertifikat für die Namen oder Adressen, die der andere Computer verwenden wird. Es ist ein Jahr gültig. Der Bildschirm zeigt seinen SHA-256-Fingerabdruck: Prüfen Sie ihn auf dem anderen Computer, bevor Sie dem Zertifikat vertrauen.
2. Erstellen Sie einen Schlüssel: Geben Sie ihm einen Namen, was er tun darf und optional ein Enddatum. Kopieren Sie ihn jetzt. Er wird nur einmal angezeigt, und IbexWall behält nur einen Hash.
3. Wählen Sie, wo gelauscht wird (`127.0.0.1` hält es auf diesem Computer; `0.0.0.0` mit einem Port lässt andere Computer herein), und schalten Sie es ein.
4. Bewahren Sie den Schlüssel auf dem anderen Computer in der Umgebungsvariablen `IBEXWALL_MCP_TOKEN` auf.

Auf der Kommandozeile erstellt `ibexctl mcp token --name "work laptop" --preset propose --expires 2027-01-31` einen Schlüssel und plant die Änderung, die ihn zulässt, und `ibexctl mcp config claude-code --url https://HOST:PORT/mcp` gibt den Schnipsel für den Fernzugriff aus.

Um einen Schlüssel zu entfernen, klicken Sie daneben auf **Entfernen** und wenden Sie die Änderung an. Er funktioniert dann sofort nicht mehr. Ein gestohlener Schlüssel funktioniert, bis er entfernt wird oder abläuft, geben Sie Schlüsseln daher ein Enddatum.
