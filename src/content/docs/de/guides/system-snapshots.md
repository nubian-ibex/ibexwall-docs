---
title: "Systemschnappschüsse"
description: "Lassen Sie snapper rund um riskante Änderungen einen Systemschnappschuss erstellen."
sidebar:
  order: 9
---

:::note
Verfügbar ab 0.6.0.
:::

IbexWall kann seine eigenen Änderungen rückgängig machen, doch dafür braucht es einen Rechner, der noch startet. Wenn Sie [snapper](http://snapper.io/) verwenden, kann IbexWall es vor einer riskanten Änderung um einen Systemschnappschuss bitten und danach um einen weiteren. Dies ist aus, bis Sie es einschalten.

## Was Sie brauchen

- snapper installiert, mit einer Konfiguration namens `root`, die `/` abdeckt. Dafür ist meist ein Btrfs- oder LVM-Thin-Wurzeldateisystem nötig.
- IbexWall richtet snapper nicht ein. Folgen Sie der Anleitung Ihrer Distribution, zum Beispiel `snapper -c root create-config /` auf einem geeigneten Btrfs-System.

## Einschalten

Öffnen Sie in der Anwendung die **Einstellungen** und verwenden Sie **Systemschnappschüsse**. Wo keine Schnappschüsse erstellt werden können, sagt der Bildschirm warum, und der Schalter bleibt aus. Auf der Kommandozeile:

```sh
ibexctl snapshots status
ibexctl snapshots on
```

## Welche Änderungen

Als riskant markierte Änderungen: solche, die Netzwerk, Anmeldung oder Start betreffen, und solche, die zum Rückgängigmachen einen Neustart brauchen. Die Prüfung sagt, dass zuerst ein Schnappschuss erstellt wird. Andere Änderungen erstellen keinen Schnappschuss. Enthält eine Prüfung mehrere Änderungen, werden die mit Schnappschuss zuerst angewendet, sodass der Schnappschuss vor allen liegt.

## Was geschieht

1. IbexWall speichert seine [Einstellungsdatei](/de/guides/settings-file/) in `/etc/ibexwall/state-export.json`, damit der Schnappschuss enthält, was Sie gewählt hatten.
2. snapper erstellt den ersten Schnappschuss. **Schlägt das fehl, wird nichts geändert** und der Grund angezeigt.
3. Die Änderung wird angewendet.
4. snapper erstellt den zweiten Schnappschuss, der mit dem ersten verknüpft ist. Schlägt dieser fehl, bleibt die Änderung bestehen, und Sie werden informiert.

Der **Verlauf** zeigt die Schnappschussnummern. Beide Schnappschüsse nutzen die `number`-Bereinigung von snapper, sodass Ihre snapper-Grenzwerte bestimmen, wie lange sie aufbewahrt werden, und `snapper list` zeigt sie mit der IbexWall-Transaktion in ihren Benutzerdaten.

Wenn snapper nicht mehr funktioniert und Sie eine Änderung anwenden müssen, schalten Sie Systemschnappschüsse aus.

## Wiederherstellen

IbexWall stellt nie einen Schnappschuss wieder her und löscht auch keinen: Verwenden Sie snapper nach dessen Dokumentation und der Ihrer Distribution. Eine Wiederherstellung betrifft alles im Schnappschuss, nicht nur das, was IbexWall geändert hat. Um nur die Änderungen von IbexWall rückgängig zu machen, verwenden Sie den **Verlauf** oder einen [Wiederherstellungspunkt](/de/concepts/plans-and-rollback/).

## Timeshift

IbexWall steuert Timeshift nicht. Wenn Sie es verwenden, erstellen Sie vor einer Änderung, bei der Sie unsicher sind, von Hand einen Schnappschuss.
