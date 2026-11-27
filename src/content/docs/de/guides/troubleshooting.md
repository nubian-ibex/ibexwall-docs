---
title: "Fehlerbehebung"
description: "Was Sie prüfen, wenn IbexWall nicht antwortet, ein Plugin ausfällt, eine Änderung rückgängig gemacht wird oder das Netzwerk stoppt."
sidebar:
  order: 7
---

## Der Daemon antwortet nicht

Das Fenster meldet „Der IbexWall-Dienst ist nicht erreichbar“, oder `ibexctl` gibt `cannot reach ibexwalld at /run/ibexwall/core.sock` aus. Ihre Schutzfunktionen arbeiten weiter: Das Fenster kann nur ihren Zustand nicht lesen.

```sh
systemctl status ibexwalld.socket ibexwalld.service
journalctl -u ibexwalld -b
```

Der Socket sollte aktiv sein. Der Daemon wird beim ersten Verbindungsversuch vom Socket gestartet, daher startet ihn `ibexctl status`. Ist der Socket nicht aktiv, starten Sie ihn mit `sudo systemctl start ibexwalld.socket`. Startet der Daemon nicht, sagt das Journal warum.

Lautet die Meldung „Berechtigung erforderlich“, darf Ihr Konto diese Informationen nicht lesen. Bitten Sie einen Administrator, die in der Meldung genannte polkit-Aktion zu erlauben.

## Nach einer Änderung der DNS-Konfiguration werden keine Namen aufgelöst

Wenn der Computer die DNS-Konfiguration, auf die Sicheres DNS angewendet wurde, nicht mehr verwendet (systemd-resolved entfernt oder deaktiviert, `/etc/resolv.conf` ersetzt), bleibt die Sperre für unverschlüsseltes DNS bestehen, und möglicherweise antwortet nichts. Machen Sie die Änderungen von Sicheres DNS rückgängig, die neueste zuerst, im **Verlauf** oder auf der Kommandozeile:

```sh
ibexctl history
sudo ibexctl rollback TRANSACTION_ID
```

Ab 0.7.0 meldet der Bildschirm Sicheres DNS diesen Zustand, auch direkt nach einem Neustart. In älteren Versionen zeigt er möglicherweise das letzte Ergebnis von vor der Änderung, bis Sie auf **Jetzt prüfen** klicken. Das Rückgängigmachen kann systemd-resolved wieder einschalten, weil das sein Zustand beim Anwenden der Änderung war.

## Das Fenster öffnet sich leer

Bei manchen Grafikkonfigurationen zeigt die Webansicht, die das Fenster zeichnet, nichts an. In VMware- und VirtualBox-Gästen mit einer X11-Sitzung behandelt IbexWall das ab 0.6.0 selbst. Andernorts oder bei einer älteren Version starten Sie es mit ausgeschaltetem WebKitGTK-Renderer, der das verursacht:

```sh
WEBKIT_DISABLE_DMABUF_RENDERER=1 ibexwall-desktop
```

Wenn das hilft, melden Sie bitte Ihren Grafikadapter. Die [Tauri-Seite zu Grafikproblemen unter Linux](https://v2.tauri.app/develop/debug/linux-graphics/) nennt weitere Umgehungen.

## Eine Änderung fragt nach einem Passwort oder schlägt ohne Nachfrage fehl

Das Einschalten eines Plugins, das Ändern der Firewall oder des DNS und das Rückgängigmachen einer Änderung erfordern einen Administrator des Computers. Die Anwendung zeigt „Warte auf Autorisierung“, und Ihr Desktop zeigt seinen Passwortdialog; geben Sie dort Ihr Passwort ein. Liegt der Dialog hinter einem anderen Fenster, suchen Sie ihn in der Taskleiste.

- „Die Änderung wurde nicht autorisiert“: Das Passwort war falsch, der Dialog wurde geschlossen oder Ihr Konto ist kein Administrator. Bitten Sie einen Administrator, oder lassen Sie ihn sein Passwort eingeben.
- „es konnte kein Passwortdialog angezeigt werden“: Für Ihre Sitzung läuft kein Authentifizierungsagent. Das ist über SSH, auf einer Textkonsole und bei manchen minimalen Fenstermanagern der Fall. Führen Sie die Änderung mit `sudo ibexctl` aus, oder starten Sie mit Ihrem Fenstermanager einen polkit-Agenten.
- `ibexctl` gibt `AuthenticationRequired` aus: Es wurde ohne Terminal oder mit `--no-ask-password` ausgeführt. Führen Sie es in einem Terminal oder mit `sudo` aus.

## Ein Plugin zeigt einen Fehler

Ein Plugin, das nicht mehr antwortet, wird neu gestartet und als eingeschränkt markiert. `ibexctl status` listet auf, was eingeschränkt ist. Jedes Plugin läuft als eigene Unit:

```sh
systemctl status ibexwall-plugin-dns.service
journalctl -u ibexwall-plugin-dns -b
```

Ersetzen Sie `dns` durch den Kurznamen des Plugins (`net.dns` ist `ibexwall-plugin-dns`). Ein Plugin „Mit diesem System nicht kompatibel“ trifft auf Ihre Distribution nicht zu. Wird ein Plugin abgelehnt, weil die Signatur seines Manifests nicht stimmt, wurden die Paketdateien verändert; installieren Sie das Paket neu und [prüfen Sie Ihren Download](/reference/release-verification/).

Plugins, die auf externe Werkzeuge angewiesen sind (ClamAV, nmap, Lynis und andere), melden das fehlende Werkzeug, bis Sie es installieren.

## Eine Änderung wurde rückgängig gemacht

Öffnen Sie den **Verlauf**. „Rückgängig gemacht“ bedeutet, dass Sie oder ein Zeitlimit sie zurückgenommen haben. „Fehlgeschlagen (rückgängig gemacht)“ bedeutet, dass das Anwenden nicht abgeschlossen wurde, sodass IbexWall alles zurückgesetzt hat. Eine Änderung, die Ihr Netzwerk betreffen konnte und nicht rechtzeitig bestätigt wurde, wird von selbst rückgängig gemacht; das ist so gewollt. Wenden Sie sie erneut an und klicken Sie auf **Änderungen behalten**, bevor der Countdown endet.

## Sie haben das Netzwerk verloren

Änderungen, die das Netzwerk unterbrechen können (Firewall-Regeln, Sicheres DNS, Notfallmodus), werden von selbst zurückgenommen, wenn Sie sie nicht bestätigen, standardmäßig nach 60 Sekunden. Warten Sie den Countdown ab. Wenn Sie das Fenster nicht verwenden können, funktionieren `ibexctl history` und `ibexctl rollback TRANSACTION_ID` im Terminal.

Stirbt der Daemon selbst, fällt IbexWall offen aus: Das Netzwerk funktioniert weiter. Schlägt der Resolver von Sicheres DNS dreimal in 60 Sekunden fehl, stellt eine Sicherheitsvorrichtung den System-Resolver wieder her. Wenn Sie in einem Hotel- oder Flughafennetz sind, siehe die Schritte für Captive Portals unter [Sicheres DNS](/de/guides/secure-dns/).

## Ablehnung durch SELinux oder AppArmor

Unter Fedora suchen Sie so nach Ablehnungen:

```sh
sudo ausearch -m avc -ts recent
```

Unter Ubuntu und Debian:

```sh
sudo journalctl -k | grep -i apparmor
```

Die Richtlinien wurden über die gesamte Arbeitslast ohne eine einzige Ablehnung erprobt, daher ist eine Ablehnung einen Fehlerbericht wert. Fügen Sie die Zeile bei. Um die Richtlinie als Ursache auszuschließen, können Sie `ibexwall-selinux` oder `ibexwall-apparmor` entfernen; der Rest von IbexWall funktioniert weiter.

## Wo die Protokolle liegen

- `journalctl -u ibexwalld`: der Daemon.
- `journalctl -u ibexwall-plugin-NAME`: ein Plugin.
- `journalctl -u ibexwall-dns`: der Resolver von Sicheres DNS.
- `journalctl -u ibexwall-monitor`: der Verbindungsmonitor.
- `journalctl -u ibexwall-mcp`: der MCP-Server.
- `journalctl --user -u ibexwall-agent`: der Sitzungsagent, der Benachrichtigungen anzeigt.

Die Protokolle von IbexWall enthalten keine Geheimnisse und keine abgefragten DNS-Namen.

## Ein Problem melden

Eröffnen Sie ein Issue unter [github.com/nubian-ibex/ibexwall/issues](https://github.com/nubian-ibex/ibexwall/issues) mit:

- der Ausgabe von `ibexctl status`,
- Ihrer Distribution und deren Version,
- dem, was Sie getan haben, was Sie erwartet haben und was passiert ist,
- den relevanten Zeilen aus dem Journal.

Sehen Sie zuerst durch, was Sie einfügen. Entfernen Sie Zugriffsschlüssel (`ibx_...`), VPN-Profile und private Schlüssel sowie alles mit Ihrem Namen oder Adressen, das privat bleiben soll. IbexWall blendet private Dateien in Vorschauen aus, aber die Historie Ihres Terminals müssen Sie selbst prüfen.

Um ein Sicherheitsproblem zu melden, eröffnen Sie kein öffentliches Issue. Verwenden Sie [GitHub Security Advisories](https://github.com/nubian-ibex/ibexwall/security/advisories/new).
