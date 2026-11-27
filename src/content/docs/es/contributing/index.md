---
title: "Contribuir"
description: "Cómo compilar, probar y enviar cambios a IbexWall."
sidebar:
  order: 1
---

IbexWall se ejecuta como root en los equipos de la gente, así que los cambios deben cumplir un listón alto: la seguridad y la posibilidad de deshacer van antes que las funciones y la velocidad. Esta página cubre la parte práctica. El código está en [github.com/nubian-ibex/ibexwall](https://github.com/nubian-ibex/ibexwall). Para añadir un idioma, consulta [Traducir](/es/contributing/translating/).

## El equipo anfitrión nunca se cambia

Esta es la primera regla. Durante el desarrollo, nunca apliques nftables, sysctl, ajustes de DNS, unidades de systemd ni eBPF en tu propia máquina, y no uses `sudo` en scripts. El comportamiento del sistema se prueba de dos formas seguras:

- en máquinas virtuales, con `cargo xtask vm-test`;
- con `IBEXWALL_ROOT`, que hace que IbexWall apunte a un directorio en lugar de `/`, junto con las implementaciones falsas del sistema en `ibexwall-sys`.

Los artefactos propios de IbexWall son lo único que escribe: `table inet ibexwall` y archivos con `ibexwall` en el nombre. Los plugins proponen y el núcleo ejecuta, así que un nuevo efecto sobre el sistema necesita una operación tipada, una declaración en el manifiesto del plugin, una inversa y pruebas. Sin llamadas a la shell.

## Preparación

- Rust con la cadena de herramientas fijada en `rust-toolchain.toml`.
- `cargo install cargo-nextest cargo-deny`.
- `pnpm` para la interfaz en `ui/`.
- Para las pruebas en máquinas virtuales: `qemu-system-x86_64`, `qemu-img`, `genisoimage`, `curl` y `/dev/kvm`.

## Compilar y probar

```sh
cargo fmt --all
cargo clippy --workspace --all-targets -- -D warnings
cargo nextest run --workspace
cargo deny check
cargo xtask schemas --check
```

Si cambias un tipo en `ibexwall-proto`, ejecuta `cargo xtask schemas` y haz commit del `spec/` regenerado en el mismo commit.

Para la interfaz:

```sh
pnpm -C ui test
pnpm -C ui lint
pnpm -C ui e2e
```

## Probar la aplicación sin tocar tu sistema

`scripts/dev-sandbox.sh` abre la aplicación de escritorio contra un demonio aislado que usa `IBEXWALL_ROOT`, así que no se instala en tu máquina ninguna política de polkit, unidad ni regla de nftables. Compila primero el frontend y los binarios; el comentario al principio del script enumera las órdenes. El demonio del entorno aislado autoriza solo al usuario actual y se detiene, con sus plugins, cuando se cierra la ventana.

## La matriz de máquinas virtuales

Las máquinas virtuales ejecutan lo real: systemd, polkit y activación por socket.

```sh
cargo xtask vm-test --distro fedora --phase f1
```

Las distribuciones son `fedora`, `ubuntu-24.04`, `ubuntu-26.04`, `debian` y `arch`. Las imágenes son las imágenes de nube oficiales, comprobadas con sus sumas de verificación y guardadas en caché en `~/.cache/ibexwall/vm/`. La fase de empaquetado, `--phase f10`, construye los paquetes, los instala, hace cambios reales, actualiza, elimina y comprueba que no queda nada.

## Commits y firma de conformidad

- Usa Conventional Commits (`feat:`, `fix:`, `docs:`, `ci:`), con el asunto en modo imperativo.
- Cada commit necesita una firma DCO: `git commit -s`. El trailer debe coincidir con el autor del commit. No hay CLA.
- Un cambio lógico por commit. Separa las refactorizaciones de los cambios de comportamiento.
- Las pruebas acompañan al cambio: pruebas unitarias para la lógica, pruebas en máquinas virtuales o con implementaciones falsas para todo lo que toca el sistema, y pruebas de caos para la red o el DNS.
- Cada cadena de la interfaz se entrega con texto en inglés y en portugués (Brasil) en el mismo commit.
- Las dependencias nuevas necesitan una justificación, y sus licencias deben ajustarse a `deny.toml`.

## Informar de un problema de seguridad

No abras una incidencia pública. Usa [GitHub Security Advisories](https://github.com/nubian-ibex/ibexwall/security/advisories/new).
