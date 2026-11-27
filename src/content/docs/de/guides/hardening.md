---
title: "Härtung"
description: "Wählen Sie empfohlene Einstellungen für Kernel, Netzwerk, Dateisystem und Module, prüfen Sie sie und wenden Sie sie in einem Plan an."
sidebar:
  order: 1
---

Der Bildschirm **Härtung** listet 26 Einstellungen aus veröffentlichten Sicherheitsleitfäden auf, etwa dem Linux Hardening Guide von madaidans, der Dokumentation des Linux-Kernels und den Empfehlungen der ANSSI für GNU/Linux-Systeme. Bei jeder sehen Sie, woher sie stammt und was sie beeinträchtigen kann. Sie markieren die gewünschten, prüfen die Änderung und wenden sie an.

Oben auf dem Bildschirm steht, wie viele bereits aktiv sind, zum Beispiel „2 von 26 empfohlenen Einstellungen sind bereits aktiv.“

## Die Bereiche

Die Einstellungen sind nach Bereichen gruppiert: Kernel, Speicher, Dateien und Einhängepunkte und Netzwerk. Jede zeigt einen Status:

- **Aktiv:** Die Einstellung entspricht bereits der Empfehlung.
- **Nicht angewendet:** Sie tut es nicht, und Sie können sie markieren.
- **Nicht feststellbar:** IbexWall konnte den aktuellen Wert nicht lesen.

Das Anwenden läuft über das zuständige Plugin: Kernel-Härtung (`system.sysctl`) für Kernel-Parameter, Kernel-Module (`system.modules`) für Modulsperren und Temporäre Einhängepunkte (`system.mounts`) für `/tmp`.

## Risikostufen

Jede Einstellung trägt eine von drei Kennzeichnungen:

- **Geringes Risiko:** keine bekannte Auswirkung auf die normale Nutzung.
- **Kann einige Programme beeinträchtigen:** Ein von Ihnen verwendetes Programm verhält sich möglicherweise anders.
- **Kann Dinge beschädigen:** Rechnen Sie damit, dass etwas nicht mehr funktioniert. Lesen Sie zuerst, was beeinträchtigt werden kann.

Eine Einstellung, die etwas beeinträchtigen kann, zeigt eine Zeile „Kann beeinträchtigen“. Beispiele aus der Liste:

- Das Abschalten unprivilegierter Sandboxes (User Namespaces) legt Flatpak, die Sandboxes von Chromium und Firefox, rootlose Container und viele AppImages lahm.
- Das Sperren von Netzwerkdateisystemen oder Bluetooth legt alles lahm, was sie verwendet.
- Programme nicht aus `/tmp` auszuführen kann Installationsprogramme und Werkzeuge stoppen, die dort entpacken.
- Pakete mit gefälschter Absenderadresse zu verwerfen kann manche VPNs und Rechner mit mehreren Netzwerkrouten beeinträchtigen.
- IPv6-Router-Ankündigungen zu ignorieren kann IPv6 in den meisten Heimnetzen lahmlegen.
- eBPF auf Administratoren zu beschränken stoppt Werkzeuge, die eBPF ohne Privilegien laden. IbexWall selbst ist nicht betroffen.

Eine Einstellung, das Verbot, im laufenden Betrieb einen anderen Kernel zu laden (`kexec`), lässt sich erst nach dem nächsten Neustart rückgängig machen. Ihre Beschreibung sagt das.

## Was für Sie vorausgewählt ist

Wenn Sie den Bildschirm öffnen, markiert IbexWall die empfohlenen Einstellungen, die noch fehlen. Das sind jene mit geringem Risiko oder nur „Kann einige Programme beeinträchtigen“, die die Leitfäden für die meisten Computer empfehlen. Fünfzehn der 26 sind in diesem Sinne empfohlen. Die übrigen elf sind zunächst nicht markiert, darunter alle mit „Kann Dinge beschädigen“. Sie können beliebig markieren oder abwählen.

## In einem Plan anwenden

1. Markieren Sie die gewünschten Einstellungen.
2. Klicken Sie auf **Änderung prüfen**. IbexWall erstellt einen Plan für alle. Eine Zeile erinnert Sie daran, wie viele Ihrer Entscheidungen Programme beeinträchtigen können, die Sie verwenden.
3. Lesen Sie die Vorschau und die Hinweise unter „Davon betroffen sein kann“.
4. Klicken Sie auf **Anwenden**, mit der Anzahl der Einstellungen auf der Schaltfläche, und genehmigen Sie mit Ihrem Passwort.
5. Wenn eine Änderung eine Bestätigung braucht, klicken Sie auf **Änderungen behalten**. Andernfalls wird sie nach dem Countdown rückgängig gemacht.

Einstellungen, die zu verschiedenen Plugins gehören, werden Plugin für Plugin angewendet. Bleibt die Änderung eines Plugins nicht erhalten, meldet der Bildschirm „Die Änderung für ... ist nicht erhalten geblieben, daher wurde der Rest nicht angewendet.“

## Sperren von etwas, das verwendet wird

Das Sperren der Netzwerkdateisysteme, der seltenen Dateisysteme oder von Bluetooth wird abgelehnt, solange etwas davon abhängt: ein Eintrag in `/etc/fstab` (ein mit `noauto` markierter zählt nicht), ein gerade eingehängtes Dateisystem oder eine verbundene Bluetooth-Tastatur oder -Maus. Ein NFS-Modul zu sperren, während `/home` ein NFS-Einhängepunkt ist, würde den nächsten Start in der Notfall-Shell enden lassen, daher nennt der Plan, was es verwendet. Wenn Sie sicher sind, planen Sie mit `confirm_in_use=true`, zum Beispiel `ibexctl plan system.modules --set 'block=["bluetooth"]' --set confirm_in_use=true`.

## SSH-Passwörter ausschalten

`ibexctl plan system.ssh --set password_auth=false` wird abgelehnt, sofern kein anmeldefähiges Konto einen autorisierten Schlüssel hat, weil Sie sich ohne einen nicht mehr anmelden könnten. Es schaltet auch die Anmeldung per keyboard-interactive aus, die weiterhin nach dem Passwort fragen würde. Unter Ubuntu und Debian hindert AppArmor das Plugin daran, `~/.ssh` zu lesen, sodass es Ihre Schlüssel nicht sehen kann: Prüfen Sie von Hand, dass ein Schlüssel funktioniert, und fügen Sie dann `--set confirm_keys=true` hinzu.

## Rückgängig machen

**Alle rückgängig machen** nimmt alles aus diesem Anwenden zurück. Sie können auch eine einzelne Änderung im [Verlauf](/de/concepts/plans-and-rollback/) rückgängig machen.

## Mehr zu jeder Einstellung

Die Projektwebsite beschreibt jede Einstellung mit ihren Quellen unter [ibexwall.com/hardening](https://ibexwall.com/hardening/). Jede Zeile in der Anwendung hat außerdem einen Link „Mehr zu dieser Einstellung“.
