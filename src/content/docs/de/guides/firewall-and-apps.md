---
title: "Firewall und Apps"
description: "Steuern Sie, wer Ihren Computer erreichen darf und welche Programme sich mit dem Netzwerk verbinden dürfen."
sidebar:
  order: 2
---

IbexWall hat zwei getrennte Kontrollen. **Firewall** bestimmt, welche Verbindungen von anderen Computern hereinkommen dürfen. **Apps und Netzwerk** bestimmt, welche Ihrer Programme hinaus dürfen.

## Die eingehende Firewall

Der Firewall-Bildschirm arbeitet über die Firewall, die Ihr System bereits verwendet. Läuft firewalld oder ufw, bittet IbexWall diese, die Änderung vorzunehmen, sodass die Regel auch in diesem Werkzeug erscheint. Der Bildschirm zeigt „Verwaltet von firewalld“ oder „Verwaltet von ufw“. Ist keines von beiden vorhanden, kann er den eigenen Schutz in `table inet ibexwall` anbieten.

Die Firewall-Steuerung ist zunächst aus. Der Bildschirm meldet „Die Firewall-Steuerung ist aus“, und eine Schaltfläche schaltet sie ein. Das Lesen des aktuellen Zustands funktioniert in beiden Fällen.

### Die vom System installierte Firewall ist aus

Ubuntu liefert ufw installiert und ausgeschaltet aus, und manche Systeme haben firewalld installiert, aber deaktiviert. Der Bildschirm zeigt dann „Die Firewall ist aus“ mit einem Schalter, der den tatsächlichen Zustand der Firewall wiedergibt. IbexWall schaltet sie über den Verwalter selbst ein (`ufw enable` oder Aktivieren und Starten von `firewalld.service`), sodass `ufw status` und `firewall-cmd --state` übereinstimmen. Zuerst erlaubt es die TCP-Dienste, die auf allen Adressen lauschen, damit eine SSH-Sitzung weiter funktioniert; entfernen Sie den Haken bei „Lauschende Dienste weiterhin erreichbar lassen“, um das zu überspringen. Sie erhalten den üblichen Countdown, um die Änderung zu behalten oder rückgängig zu machen, und das Rückgängigmachen schaltet den Verwalter wieder aus.

Auf der Kommandozeile: `ibexctl plan net.firewall --set enable_manager=true`. Um ein laufendes ufw oder firewalld auszuschalten, planen Sie `disable_manager=true`; beides in einem Plan zu verlangen wird abgelehnt, ebenso das Ausschalten des eigenen Schutzes von IbexWall (machen Sie die Änderung rückgängig, die ihn eingeschaltet hat).

Beim Einschalten einer Firewall bleiben alle TCP-Dienste erreichbar, die auf einer Nicht-Loopback-Adresse lauschen, und immer der Port, für den sshd konfiguriert ist, damit eine Fernsitzung weiter funktioniert. Ein Plan, der auch etwas Ungültiges verlangt, etwa einen Port über 65535, schlägt als Ganzes fehl, statt die Firewall einzuschalten und die Anforderung zu verwerfen.

### Basisschutz

Wenn nichts eingehende Verbindungen filtert, zeigt der Bildschirm „Die Firewall ist aus“ und bietet **Basisschutz einschalten** an. Er lehnt Verbindungen von anderen Computern ab, außer:

- Verbindungen, die Sie selbst gestartet haben,
- lokalem Verkehr,
- Netzwerkeinrichtung (DHCP, ICMP),
- den Diensten, die gerade lauschen, wenn Sie „Lauschende Dienste weiterhin erreichbar lassen“ angehakt lassen, damit Ihre aktuelle Sitzung weiter funktioniert.

Container- und VPN-Schnittstellen bleiben unberührt. Da dies Ihr Netzwerk betreffen kann, erhalten Sie nach dem Anwenden einen Countdown zur Bestätigung.

### Erlaubte Ports und Dienste

Fügen Sie einen Port (1 bis 65535, TCP oder UDP) oder einen Dienstnamen (Buchstaben, Ziffern, Bindestriche und Unterstriche, zum Beispiel `http`) hinzu und entfernen Sie sie aus den Listen der erlaubten Ports und Dienste. Jede Änderung ist ein Plan, den Sie prüfen und rückgängig machen können.

Der Bildschirm zeigt außerdem Programme, die auf jeder Adresse lauschen, sowie Regeln, die er gelesen hat, aber nicht bearbeitet.

Den Port oder den Dienst zu entfernen, den Ihr SSH-Server verwendet, oder zum Profil Unterwegs zu wechseln, würde neue SSH-Anmeldungen abschneiden, daher wird der Plan abgelehnt. Wenn Sie das wirklich wollen, fügen Sie dem Plan `confirm_ssh_cut=true` hinzu, zum Beispiel `ibexctl plan net.firewall --set remove=22/tcp --set confirm_ssh_cut=true`; der übliche Countdown macht es weiterhin rückgängig, falls Sie die Sitzung verlieren.

Manche Systeme erlauben bereits einen ganzen Bereich. Die Zone von Fedora Workstation erlaubt zum Beispiel die Ports 1025 bis 65535, daher braucht ein Port wie 9099 keine Regel: IbexWall meldet „already allowed by port 1025-65535/tcp“, statt eine hinzuzufügen, und der Bildschirm führt den Bereich unter den Regeln auf, die er nicht bearbeitet. Die Ports unter 1025 sind diejenigen, die dort eine Regel brauchen.

### Netzwerkprofile

Mit firewalld bestimmt ein Profil, wie viel von diesem Computer ein Netzwerk sehen darf: Zuhause, Arbeit, Öffentlich oder Unterwegs. Unterwegs lässt nichts Ungefragtes herein und schließt auch SSH. IbexWall listet Ihre Netzwerke auf, schlägt ein Profil vor und warnt vor offenem WLAN. Profile benötigen firewalld; mit ufw oder der eigenen Tabelle von IbexWall sind sie nicht verfügbar.

Auf der Kommandozeile:

```sh
ibexctl firewall status
ibexctl firewall allow 8080/tcp
ibexctl firewall allow service:http --yes
ibexctl firewall deny 8080/tcp
ibexctl firewall profile
ibexctl firewall profile travel --yes
```

Ohne `--yes` zeigt der Befehl den Plan und wendet nichts an.

## Netzwerksteuerung pro Programm

Der Verbindungsmonitor beobachtet, welches Programm sich wohin verbindet. Er läuft nach der Installation. Ist er aus, meldet der Bildschirm Apps und Netzwerk „Der Verbindungsmonitor ist aus“ und bietet **Verbindungsmonitor einschalten** an (er fragt nach Ihrem Passwort); `ibexctl apps monitor on` und `ibexctl apps monitor off` tun dasselbe. Wenn Sie ihn ausschalten, bleibt er auch nach Upgrades aus.

Der Bildschirm Apps und Netzwerk listet Programme ab ihrer ersten Verbindung auf und zeigt, wohin sich jedes verbindet, mit Anzahlen und Zeiten. Jedes Programm hat einen Modus:

- **Erlauben:** freier Zugriff auf das Internet.
- **Überwachen:** freier Zugriff, aber alles wird aufgezeichnet.
- **Fragen:** Sie entscheiden bei jedem neuen Ziel.
- **Blockieren:** kein Zugriff auf das Internet.

Eine Voreinstellung gilt für Programme, über die niemand entschieden hat. Legen Sie sie, ebenso wie jeden Programmmodus, über die Kommandozeile fest:

```sh
ibexctl apps list
ibexctl apps default ask
ibexctl apps set APP_KEY block
```

Verwenden Sie den Schlüssel, den `apps list` anzeigt.

### Bei der ersten Verbindung fragen

Im Modus Fragen wird das erste Paket einer neuen Verbindung angehalten, und es erscheint eine Frage: „PROGRAM möchte auf das Internet zugreifen“, mit Ziel, Programm und Adresse. Wählen Sie **Erlauben** oder **Blockieren** und wie lange die Entscheidung gemerkt wird: immer für diese App, nur für dieses Ziel oder nur dieses Mal.

Wenn Sie nicht rechtzeitig antworten (standardmäßig 30 Sekunden), wird die Verbindung zugelassen. Der Countdown wird angezeigt. Sie können auch mit `ibexctl prompts list` und `ibexctl prompts answer ID allow --scope destination` antworten.

Fragen und Blockieren benötigen einen laufenden Verbindungsmonitor. Fragen kann die Verbindungen eines Containers nicht anhalten, erlauben oder blockieren Sie diese stattdessen. Ist der Monitor aus, meldet der Bildschirm das, und nichts wird blockiert.

### Die Benachrichtigung des Agenten

Der Sitzungsagent, der mit dem Desktop-Paket installiert wird, zeigt die Frage als Benachrichtigung auf Ihrem Desktop. Er informiert Sie auch über ein Captive Portal, wie unter [Sicheres DNS](/de/guides/secure-dns/) beschrieben.

Für Flatpak-Apps verwendet **Netzwerkzugriff blockieren** eine umkehrbare Flatpak-Überschreibung. Das funktioniert für systemweit installierte Flatpak-Apps, nicht für Installationen eines einzelnen Benutzers.

Der Schalter folgt immer der Firewall selbst. Solange sie aus ist, sind die Steuerungen für Ports, Dienste und Profile ausgeblendet, damit ohne laufende Firewall nichts geändert werden kann. Ihr Ein- oder Ausschalten öffnet wie jede Änderung den Prüfbereich: **Prüfen** zeigt genau, was sich ändern würde (noch ändert sich nichts), **Anwenden** führt es aus, und **Behalten** beendet den Countdown. Ein laufendes ufw oder firewalld auszuschalten ist eine Änderung, die Sie im Verlauf rückgängig machen können, wodurch es wieder eingeschaltet wird. Der eigene nftables-Schutz von IbexWall hat keinen Ausschalter: Machen Sie die Änderung rückgängig, die ihn eingeschaltet hat.
