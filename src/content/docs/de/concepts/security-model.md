---
title: "Sicherheitsmodell"
description: "Wer in IbexWall was tun darf, wie Plugins begrenzt werden und wovor es nicht schützt."
sidebar:
  order: 4
---

IbexWall betreibt einen Daemon als root, daher lohnt es sich zu wissen, worauf dieser Daemon vertraut und worauf nicht.

## Wer was tun darf

Der Daemon lauscht auf einem Unix-Socket, `/run/ibexwall/core.sock`. Jeder lokale Benutzer kann sich damit verbinden, aber jede Methode wird über polkit geprüft, dasselbe System, das in Ihrem Desktop die Passwortabfrage anzeigt. Kann polkit nicht antworten, wird die Anfrage abgelehnt.

Eine Aktion, die ein Passwort braucht, wird nur abgefragt, wenn das aufrufende Programm danach fragt. Die Desktop-Anwendung tut das immer, daher zeigt eine Änderung den Passwortdialog Ihres Desktops, und die Antwort wird einige Minuten behalten. `ibexctl` tut es, wenn es in einem Terminal läuft (`--no-ask-password` schaltet das ab). Der MCP-Server tut es nie: Ein von ihm hinterlassener Vorschlag braucht weiterhin eine Person, die ihn in der Anwendung genehmigt. Ohne anzeigbaren Dialog, etwa über SSH, antwortet die Änderung, dass ein Passwort nötig ist, und nichts geschieht; verwenden Sie dort `sudo ibexctl`.

Ein Administrator kann ausgewählten Konten erlauben, IbexWall ohne Passworteingabe zu ändern: Fügen Sie sie der Gruppe `ibexwall-admins` hinzu (`sudo gpasswd -a NAME ibexwall-admins`). Eine polkit-Regel gibt dieser Gruppe jede IbexWall-Aktion außer der des Richtlinienanbieters. Die Gruppe ist anfangs leer, sodass sich nichts ändert, bis jemand hinzugefügt wird, und das Entfernen eines Kontos nimmt ihm den Zugriff.

Die polkit-Aktionen, die IbexWall definiert, sind:

- `com.ibexwall.read`: Status, Befunde und Ereignisse lesen. Für die aktive Desktop-Sitzung erlaubt.
- `com.ibexwall.plan`: eine Änderung simulieren. Für die aktive Desktop-Sitzung erlaubt.
- `com.ibexwall.apply`: Änderungen anwenden und bestätigen. Braucht ein Administratorpasswort.
- `com.ibexwall.rollback`: Änderungen rückgängig machen. Braucht ein Administratorpasswort.
- `com.ibexwall.plugins.manage`: Plugins ein- oder ausschalten. Braucht ein Administratorpasswort.
- `com.ibexwall.apps.decide`: eine Frage „möchte auf das Internet zugreifen“ beantworten. Für die aktive Sitzung erlaubt.
- `com.ibexwall.proposals.create`: einen Änderungsvorschlag erstellen, für Assistenten. Für die aktive Sitzung erlaubt.
- `com.ibexwall.proposals.decide`: einen Vorschlag genehmigen oder ablehnen. Braucht ein Administratorpasswort.
- `com.ibexwall.export`: Konfiguration und Daten exportieren. Für die aktive Sitzung erlaubt.
- `com.ibexwall.policy.provider`: Verwaltungsrichtlinien bereitstellen. Wird Desktop-Benutzern nicht gewährt.

Weil die Frage „möchte zugreifen“ und die Vorschlagswarteschlange für die aktive Sitzung erlaubt sind, kann ein Assistent einen Vorschlag hinterlassen, aber nur ein authentifizierter Administrator kann ihn genehmigen.

## Die Assistentengruppe

Benutzer, die einen KI-Assistenten betreiben, werden der Gruppe `ibexwall-assistants` hinzugefügt. Eine polkit-Regel gibt dieser Gruppe drei Aktionen: lesen, planen und Vorschläge erstellen. Nichts weiter. Anwenden, Rückgängigmachen, Verwalten von Plugins und das Entscheiden über Vorschläge bleiben hinter einem Passwort. Das Entfernen des Benutzers aus der Gruppe nimmt den Zugriff. Details stehen unter [Eine KI verbinden](/de/guides/connect-an-ai/).

## Plugins schlagen vor, der Kern führt aus

Ein Plugin läuft als eigener Prozess in einer abgeschotteten Unit und kann eine Änderung nur beschreiben. Der Kern prüft sie gegen das signierte Manifest des Plugins:

- Dateien dürfen nur unterhalb der aufgeführten Ordner geschrieben werden, ohne symbolischen Links zu folgen.
- Befehle laufen mit einer festen Argumentliste aus dem Manifest, ohne Shell und ohne eingefügten Text aus dem Plugin.
- Kernel-Einstellungen und Namen von Firewall-Regeln sind auf das begrenzt, was das Manifest aufführt.

Die systemd-Units der Plugins werden aus ihren Manifesten erzeugt, nie vom Plugin selbst übernommen. Ein manipuliertes Manifest scheitert an seiner Signatur und wird abgelehnt.

## Einschränkung mit AppArmor und SELinux

Über die systemd-Sandbox hinaus liefert IbexWall Richtlinien für die Programme, die nicht vertrauenswürdigen Eingaben am stärksten ausgesetzt sind.

- **Resolver:** seine eigenen Verzeichnisse, Port 53 auf Loopback, ausgehendes TLS, keine Programmausführung.
- **MCP-Server:** seine eigenen Verzeichnisse, der Steuerungs-Socket und ein lauschender TCP-Socket. Er kann keine Änderung anwenden, und die Richtlinie erlaubt es auch nicht.
- **Plugins:** das System lesen, ihren eigenen Socket behalten und nichts schreiben. AppArmor verbietet ausdrücklich das Lesen von `.ssh` und `.gnupg`.

Der Daemon ist nur unter AppArmor eingeschränkt, mit einem aus den Plugin-Manifesten erzeugten Profil. Unter SELinux bleibt er in der Dienstdomäne des Systems, weil eine Richtlinie, die jede reparierbare Datei aufführt, keinen Schutz hinzufügen würde, den Pläne, Snapshots, polkit und die Manifeste nicht schon bieten.

AppArmor-Profile werden von den Units zugewiesen, daher ist ein Programm, das Sie selbst starten, etwa ein MCP-Server, den der Client eines Assistenten über stdio ausführt, nicht eingeschränkt. Arch liefert keine Richtlinie.

## Wovor nicht geschützt wird

IbexWall beansprucht keinen vollständigen Schutz.

- **Ein Angreifer, der bereits root hat.** root kann den Daemon stoppen, das Audit-Protokoll bearbeiten und die Firewall-Tabelle entfernen. IbexWall verteidigt die Grenze zwischen Ihren Benutzerprogrammen und dem System, nicht gegen den Eigentümer des Systems.
- **Kompromittierung des Kernels, physischer Zugriff und Firmware-Implantate.** IbexWall berichtet über Secure Boot und den zugehörigen Zustand, kann sie aber nicht abwehren.
- **Umgehungen von eBPF.** Wie bei jeder Host-Firewall gibt es Umgehungen. IbexWall kombiniert eBPF mit nftables und dokumentiert die Grenzen.
- **Ein DNS-Client mit eigenem verschlüsselten Resolver.** Eine Anwendung mit eigenem DoH-Client und einem Endpunkt, den IbexWall nicht kennt, kann das Blockieren auf DNS-Ebene weiterhin umgehen.
- **Böswillige lokale Benutzer auf einem gemeinsam genutzten Rechner.** Die Berechtigungsregeln gehen von einem einzigen Desktop-Benutzer aus. Die Härtung von Mehrbenutzerservern ist nicht Teil von Version 1.0.
- **Ein irreführender Assistent.** Ein Modell kann eine überzeugende Begründung für eine schlechte Änderung schreiben. Deshalb genehmigen Sie den Plan, nicht die Worte.

Melden Sie eine Schwachstelle vertraulich über [GitHub Security Advisories](https://github.com/nubian-ibex/ibexwall/security/advisories/new).
