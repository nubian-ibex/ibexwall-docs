---
title: "Sistemas compatibles"
description: "En qué distribuciones, escritorios y sistemas derivados funciona IbexWall, y qué tan cubierto está cada uno."
sidebar:
  order: 3
---

## Cubierto por la matriz de pruebas

Cada versión ejecuta pruebas automatizadas en máquinas virtuales para estas:

- Fedora 44 y 45
- Ubuntu 24.04 LTS y 26.04
- Debian 13
- Arch Linux

Escritorios de la matriz: GNOME, KDE Plasma e Hyprland, con Xfce como mejor esfuerzo, en Wayland y X11.

## Comprobado a mano (2026-11, v0.7.x)

En escritorios reales instalamos IbexWall, ejecutamos el asistente de primera ejecución, las comprobaciones, la petición de contraseña, el agente de sesión al iniciar y una deshacer, y ejecutamos los análisis que las herramientas de cada máquina permiten (nmap, rkhunter, ClamAV y YARA):

- Fedora 45, KDE Plasma (Wayland)
- Ubuntu 26.10, KDE Plasma (Wayland)
- Debian 13, GNOME (Wayland)
- EndeavourOS (Arch), KDE Plasma (Wayland)

La aplicación y la línea de comandos también iniciaron análisis en todos ellos.

## Cobertura parcial

- openSUSE Leap 16.1: el paquete principal funciona (servicio, comprobaciones y auditoría comprobados). El paquete de escritorio todavía no es instalable, porque la dependencia de WebKitGTK tiene otro nombre de paquete allí; el soporte está previsto.
- Los análisis con SELinux en modo impositivo están comprobados en Fedora, con el módulo `ibexwall-selinux` que trae el paquete.

## Se sabe que no funciona

- **Sistemas sin systemd**, como Gentoo, Calculate Linux o antiX: los binarios funcionan, pero el servicio, los plugins y su aislamiento son servicios de systemd, y son los que mantienen todo reversible. No hay soporte de OpenRC previsto.
- **Kernels sin BTF**: el monitor de conexiones detrás de "Apps y red" funciona en modo degradado.
- **Sistemas de servidor inmutables**, como Flatcar: sin sesión gráfica ni gestor de paquetes para instalar los paquetes.

## Distribuciones derivadas

Una derivada de una familia cubierta funciona cuando trae systemd, polkit y nftables, como EndeavourOS y Omarchy (Arch). Los módulos de confinamiento siguen la base: AppArmor en las derivadas de Debian y Ubuntu, SELinux en las de Fedora y RHEL. En una derivada, instale los paquetes hechos para su base y comunique lo que se comporte distinto.
