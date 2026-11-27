---
title: "Sicheres DNS"
description: "Verschlüsseln Sie Ihre DNS-Abfragen, blockieren Sie Tracker- und Schadsoftware-Domains und verhindern Sie, dass Browser daran vorbeigehen."
sidebar:
  order: 3
---

Ihr Computer bittet einen DNS-Server, Namen in Adressen umzuwandeln, meist den, den Ihr Netzwerk bereitstellt, und dieser Server kann die Antworten sehen und verändern. Sicheres DNS betreibt auf Ihrem Computer einen kleinen Resolver, der diese Abfragen über eine verschlüsselte Verbindung an einen Anbieter sendet.

Sicheres DNS arbeitet mit systemd-resolved und ab Version 0.7.0 damit, dass NetworkManager `/etc/resolv.conf` selbst schreibt. Bei anderen Konfigurationen kann nichts angewendet werden, und der Bildschirm sagt das, bevor Sie etwas auswählen.

:::caution
Solange Sicheres DNS angewendet ist, ändern Sie nicht, wie der Computer DNS behandelt: Entfernen oder deaktivieren Sie zum Beispiel nicht systemd-resolved und ersetzen Sie nicht `/etc/resolv.conf`. Machen Sie zuerst die Änderungen von Sicheres DNS im **Verlauf** rückgängig. Andernfalls bleibt die Sperre für unverschlüsseltes DNS bestehen, und möglicherweise wird kein Name aufgelöst. Ab 0.7.0 sagt der Bildschirm das und führt Sie zum Verlauf.
:::

## Mit NetworkManager und ohne systemd-resolved

Manche Distributionen, darunter EndeavourOS, lassen NetworkManager `/etc/resolv.conf` selbst schreiben. IbexWall fügt dann eine eigene Datei hinzu, `/etc/NetworkManager/conf.d/50-ibexwall-dns.conf`, mit einer [globalen DNS-Einstellung](https://networkmanager.dev/docs/api/latest/NetworkManager.conf.html), die das gesamte System auf den lokalen Resolver richtet, und bittet NetworkManager, sie neu einzulesen. Das Rückgängigmachen der Änderung, die Sicherheitsvorrichtung und das Entfernen von IbexWall löschen die Datei und stellen das vorherige Verhalten wieder her.

Solange Sicheres DNS dort eingeschaltet ist, werden die DNS-Server und Suchdomains, die Ihre Netzwerke und VPNs anbieten, nicht verwendet. Fügen Sie für interne Namen unter [Eigene Server](#eigene-dns-server-und-unternehmen) eine Split-DNS-Route hinzu und schreiben Sie die Namen vollständig aus.

IbexWall lehnt ab und sagt warum, wenn die Datei keine Wirkung hätte oder mit einer anderen Einstellung in Konflikt geriete:

- `/etc/resolv.conf` wird nicht von NetworkManager geschrieben (eine von Ihnen gepflegte Datei oder eine Verknüpfung auf etwas anderes);
- `dns=` ist auf etwas anderes als `default` gesetzt, `dnsmasq` eingeschlossen;
- `rc-manager=` übergibt `/etc/resolv.conf` an ein anderes Werkzeug oder lässt es unverwaltet;
- eine andere globale DNS-Einstellung existiert bereits.

## Einschalten

Öffnen Sie **Sicheres DNS**. Der Status lautet „Sicheres DNS ist aus“. Schalten Sie das Plugin oben auf dem Bildschirm ein und wählen Sie dann Ihre Einstellungen in den Reitern: **Anbieter**, **Sperrlisten**, **Schutz** und **Eigene Server**. Ein Punkt an einem Reiter bedeutet, dass er eine noch nicht angewendete Änderung enthält. Änderungen aus allen Reitern summieren sich in der Leiste unten („2 Änderungen bereit“); klicken Sie auf **Prüfen und anwenden**, um den Plan zu sehen, anzuwenden und zu behalten. Nichts ändert sich, bis Sie anwenden, und die Änderung kann Ihr Netzwerk betreffen, daher erhalten Sie einen Countdown, um sie zu behalten oder rückgängig zu machen.

Wenn es funktioniert, lautet der Status „Ihre DNS-Abfragen sind verschlüsselt“.

### Einen Anbieter wählen

- **Quad9:** speichert keine IP-Adressen von Nutzern.
- **Cloudflare:** kürzt IP-Adressen und löscht sie innerhalb von 25 Stunden.
- **AdGuard DNS:** verarbeitet keine personenbezogenen Daten, nur allgemeine Nutzungsstatistiken.
- **DNS4EU (schützend):** siehe die Datenschutzdokumentation des Anbieters.

Jeder zeigt seinen Rechtsraum. Lesen Sie die eigene Richtlinie des Anbieters, bevor Sie sich auf diese Zusammenfassungen verlassen.

### Wählen, wie Abfragen verschlüsselt werden

DNS over TLS wird empfohlen. DNS over HTTPS, DNS over HTTPS mit HTTP/3 und DNS over QUIC werden ebenfalls angeboten.

### Blockieren

Wählen Sie eine Sperrliste oder Keine: HaGeZi (Light, Normal, Pro, Pro++, Ultimate), OISD (small, big) oder StevenBlack unified hosts. HaGeZi Pro empfehlen die Autoren; Ultimate kann Websites beeinträchtigen. Der Bildschirm geht vom aktuell Angewendeten aus, sodass Sie nach einer Änderung den gewählten Anbieter und die Liste sehen. Listen liegen in `/var/lib/ibexwall-dns/blocklists`, werden über HTTPS heruntergeladen, Name für Name geprüft und in einem Schritt ersetzt, sodass ein fehlgeschlagener oder leerer Download nie eine funktionierende Liste ersetzt.

### Unverschlüsseltes DNS ablehnen

Wenn eingeschaltet, können Programme keine einfachen DNS-Abfragen (Port 53) oder DoT-Abfragen (Port 853) am sicheren DNS vorbei senden. Loopback bleibt offen. DNS over HTTPS auf Port 443 lässt sich nicht pauschal blockieren, daher lehnt IbexWall zusätzlich bekannte DoH-Endpunkte am Resolver ab.

### Browser am Umgehen hindern

Mit Ihrer Zustimmung schreibt IbexWall die Browser-Richtlinie, die Firefox, Chrome, Chromium, Brave und Edge daran hindert, eigene DoH-Server zu verwenden. Es werden nur Browser angepasst, die auf diesem Computer installiert sind, und das Rückgängigmachen der Änderung entfernt die Richtlinie.

## Captive Portals

Anmeldeseiten in Hotels und an Flughäfen blockieren oft die verschlüsselte Verbindung, sodass die Seite eventuell nicht lädt. IbexWall erkennt das Portal, und der Agent zeigt eine Benachrichtigung mit den Schritten: „Unverschlüsseltes DNS ablehnen“ ausschalten, anmelden und wieder einschalten. IbexWall hebt den Schutz nie von sich aus auf, sodass ein gefälschtes Portal Ihren Computer nicht schwächen kann.

## Eigene DNS-Server und Unternehmen

Wählen Sie **Meine eigenen Server statt eines Anbieters verwenden**, um Ihren Router, den Server Ihres Unternehmens oder den Ihres VPN zu nutzen. Geben Sie den ersten Server als IP-Adresse an, optional einen zweiten, und wie er erreicht wird: verschlüsselt (DNS over TLS, mit dem Namen in seinem Zertifikat) oder, bei einem Server in Ihrem eigenen Netzwerk, ohne Verschlüsselung. IbexWall lehnt unverschlüsseltes DNS an eine öffentliche Adresse ab und warnt Sie, wenn ein lokaler Server unverschlüsselte Abfragen erhält.

Für **Split DNS** listen Sie die internen Domains (zum Beispiel die Ihres Unternehmens) und den Server auf, der sie beantwortet. Diese Namen gehen an diesen Server; alles andere nutzt die Server oben.

Bietet Ihr Netzwerk eigene DNS-Server an, listet der Bildschirm sie auf und tut nichts mit ihnen, bis Sie einen wählen.

## Ein vorhandener dnscrypt-proxy

Wenn Ihre Abfragen den Computer bereits verschlüsselt über dnscrypt-proxy verlassen, erkennt IbexWall ihn an seiner Konfiguration und an systemd, sagt das und lässt ihn unangetastet. Läuft er, wird aber von Ihrem System nicht verwendet, sagt IbexWall Ihnen das und schlägt nichts vor.

## Prüfen, ob es funktioniert

Der Bildschirm zeigt Zähler seit dem Start des Resolvers: von der Liste blockierte Domains, Versuche, andere DoH-Server zu erreichen, verschlüsselt weitergeleitete Abfragen und Fehler beim Upstream. Er erfasst nur Anzahlen, nie, welche Domains Sie abfragen. `resolvectl status` zeigt, welchen Server Ihr System verwendet; mit NetworkManager allein führt `/etc/resolv.conf` `127.0.0.153` auf.

Stirbt der Resolver, wird er neu gestartet. Nach drei Fehlern in 60 Sekunden entfernt eine Sicherheitsvorrichtung die Durchsetzung und stellt den System-Resolver wieder her, damit die Namensauflösung erhalten bleibt. Eine nicht rechtzeitig bestätigte Änderung wird ebenfalls rückgängig gemacht.

## Ausschalten

Machen Sie im [Verlauf](/de/concepts/plans-and-rollback/) die Änderung rückgängig, die es eingeschaltet hat. Dadurch werden die von IbexWall hinzugefügten Dateien entfernt und der System-Resolver wiederhergestellt. Der Schalter oben auf dem Bildschirm schaltet das Plugin Sicheres DNS selbst ein oder aus; machen Sie zuerst die Änderung rückgängig, damit das System zurückgesetzt ist, bevor das Plugin stoppt.
