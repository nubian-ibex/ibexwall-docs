---
title: "Mitwirken"
description: "Wie Sie Änderungen an IbexWall bauen, testen und einreichen."
sidebar:
  order: 1
---

IbexWall läuft als root auf den Computern der Menschen, daher gelten für Änderungen hohe Anforderungen: Sicherheit und die Möglichkeit zum Rückgängigmachen gehen vor Funktionen und Geschwindigkeit. Diese Seite behandelt die praktische Seite. Der Code steht unter [github.com/nubian-ibex/ibexwall](https://github.com/nubian-ibex/ibexwall). Wie Sie eine Sprache hinzufügen, steht unter [Übersetzen](/de/contributing/translating/).

## Der Host wird nie verändert

Das ist die erste Regel. Wenden Sie in der Entwicklung niemals nftables, sysctl, DNS-Einstellungen, systemd-Units oder eBPF auf Ihrem eigenen Rechner an und verwenden Sie in Skripten kein `sudo`. Das Systemverhalten wird auf zwei sichere Arten getestet:

- in virtuellen Maschinen, mit `cargo xtask vm-test`;
- mit `IBEXWALL_ROOT`, das IbexWall auf ein Verzeichnis statt auf `/` richtet, zusammen mit den nachgebildeten Systemimplementierungen in `ibexwall-sys`.

IbexWall schreibt ausschließlich seine eigenen Artefakte: `table inet ibexwall` und Dateien mit `ibexwall` im Namen. Plugins schlagen vor und der Kern führt aus, daher braucht eine neue Wirkung auf das System eine typisierte Operation, eine Deklaration im Plugin-Manifest, eine Umkehrung und Tests. Keine Shell-Aufrufe.

## Einrichtung

- Rust mit der in `rust-toolchain.toml` festgelegten Toolchain.
- `cargo install cargo-nextest cargo-deny`.
- `pnpm` für die Oberfläche in `ui/`.
- Für VM-Tests: `qemu-system-x86_64`, `qemu-img`, `genisoimage`, `curl` und `/dev/kvm`.

## Bauen und testen

```sh
cargo fmt --all
cargo clippy --workspace --all-targets -- -D warnings
cargo nextest run --workspace
cargo deny check
cargo xtask schemas --check
```

Wenn Sie einen Typ in `ibexwall-proto` ändern, führen Sie `cargo xtask schemas` aus und committen Sie das neu erzeugte `spec/` im selben Commit.

Für die Oberfläche:

```sh
pnpm -C ui test
pnpm -C ui lint
pnpm -C ui e2e
```

## Die Anwendung ausprobieren, ohne Ihr System anzurühren

`scripts/dev-sandbox.sh` öffnet die Desktop-Anwendung gegen einen abgeschotteten Daemon, der `IBEXWALL_ROOT` verwendet, sodass keine polkit-Richtlinie, Unit oder nftables-Regel auf Ihrem Rechner installiert wird. Bauen Sie zuerst das Frontend und die Programme; der Kommentar am Anfang des Skripts nennt die Befehle. Der Sandbox-Daemon autorisiert nur den aktuellen Benutzer und wird zusammen mit seinen Plugins beendet, wenn das Fenster geschlossen wird.

## Die VM-Matrix

Virtuelle Maschinen führen das echte System aus: systemd, polkit und Socket-Aktivierung.

```sh
cargo xtask vm-test --distro fedora --phase f1
```

Die Distributionen sind `fedora`, `ubuntu-24.04`, `ubuntu-26.04`, `debian` und `arch`. Die Images sind die offiziellen Cloud-Images, die gegen ihre Prüfsummen geprüft und unter `~/.cache/ibexwall/vm/` zwischengespeichert werden. Die Paketierungsphase, `--phase f10`, baut die Pakete, installiert sie, nimmt echte Änderungen vor, aktualisiert, entfernt und prüft, dass nichts zurückbleibt.

## Commits und Sign-off

- Verwenden Sie Conventional Commits (`feat:`, `fix:`, `docs:`, `ci:`), mit der Betreffzeile im Imperativ.
- Jeder Commit braucht ein DCO-Sign-off: `git commit -s`. Der Trailer muss zum Autor des Commits passen. Es gibt kein CLA.
- Eine logische Änderung pro Commit. Halten Sie Refactorings getrennt von Verhaltensänderungen.
- Tests gehören zur Änderung: Unit-Tests für die Logik, Tests in VMs oder mit Nachbildungen für alles, was das System berührt, und Chaostests für Netzwerk oder DNS.
- Jede Oberflächenzeichenkette wird im selben Commit mit englischem und portugiesischem (Brasilien) Text geliefert.
- Neue Abhängigkeiten brauchen eine Begründung, und ihre Lizenzen müssen zu `deny.toml` passen.

## Ein Sicherheitsproblem melden

Eröffnen Sie kein öffentliches Issue. Verwenden Sie [GitHub Security Advisories](https://github.com/nubian-ibex/ibexwall/security/advisories/new).
