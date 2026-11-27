---
title: "Plugins"
description: "Qué es un plugin, qué cubren los 32 oficiales y qué puede hacer un plugin."
sidebar:
  order: 2
---

Cada protección de IbexWall es un plugin. Un plugin lee parte de tu sistema, informa de hallazgos y, cuando puede arreglar algo, describe el cambio. Nunca aplica el cambio él mismo: lo hace el núcleo, mediante el mismo [plan, instantánea, aprobación y reversión](/es/concepts/plans-and-rollback/) que todo lo demás.

## Tipos

- **Comprobación** (se muestra como "Solo lectura"): lee el sistema e informa. No puede cambiar nada.
- **Control** (se muestra como "Cambia el sistema"): además propone cambios, como una regla de cortafuegos o un ajuste del kernel. Un plugin de control siempre es también una comprobación.

Cada plugin tiene además un origen, que se muestra en su tarjeta: Oficial, Comunidad o Local.

## Los 32 plugins oficiales

La lista completa, con lo que lee y cambia cada uno, está en el [catálogo de plugins](/es/reference/plugins/). Por área:

- **Red:** DNS seguro (`net.dns`), Cortafuegos (`net.firewall`), Puertos abiertos, vistos con nmap (`net.exposure`), Hora segura (NTS) (`net.nts`), VPN e interruptor de corte (`net.vpn`), Privacidad del Wi-Fi (`net.wifi`).
- **Aplicaciones:** Acceso a la red de Flatpak (`apps.flatpak-network`), Permisos de Flatpak (`apps.flatpak-perms`).
- **Refuerzo del sistema:** Refuerzo (`system.hardening`), Refuerzo del kernel (`system.sysctl`), Módulos del kernel (`system.modules`), Montajes temporales (`system.mounts`), Volcados de memoria (`system.coredump`).
- **Estado del sistema:** Postura del sistema (`system.posture`), Puertos expuestos (`system.ports`), Cuentas (`system.accounts`), Servidor SSH (`system.ssh`), Bloqueo de pantalla (`system.session-lock`), Firmware (`system.firmware`), Actualizaciones automáticas (`system.updates`).
- **Auditorías y asistentes:** Auditoría de seguridad con Lynis (`system.audit`), Comprobación del perfil de seguridad con OpenSCAP (`system.openscap`), Asistentes de IA (`system.assistant`).
- **Equipo:** Antimalware (`endpoint.av`), Integridad de archivos (`endpoint.integrity`), Modo de emergencia (`endpoint.isolate`), Persistencia (`endpoint.persistence`), Análisis de rootkits (`endpoint.rootkit`).
- **Dispositivos y privacidad:** Protección USB (`device.usb`), Cámara y micrófono (`privacy.camera-mic`), Telemetría (`privacy.telemetry`).
- **Vulnerabilidades:** Vulnerabilidades conocidas (`vuln.cves`).

Algunos plugins usan herramientas externas que instalas tú: ClamAV y YARA, rkhunter y chkrootkit, nmap, Lynis, OpenSCAP, USBGuard, chrony. IbexWall no las incluye.

## Activar o desactivar un plugin

Abre **Plugins**. Cada plugin muestra Activado o Desactivado, y un panel de detalle enumera sus hallazgos abiertos y lo que puede hacer. Algunos plugins empiezan activados, como Postura del sistema, Refuerzo y Refuerzo del kernel. Otros empiezan desactivados, como DNS seguro, Cortafuegos y Antimalware, porque cambian cosas o ejecutan análisis.

En la línea de órdenes:

```sh
ibexctl plugins list
ibexctl plugins info net.dns
ibexctl plugins enable net.dns
ibexctl plugins disable net.dns
```

Activar y desactivar pide una contraseña de administrador. Un plugin que el sistema no puede usar muestra "No es compatible con este sistema", y un plugin que controla una política de la organización muestra "Establecido por tu organización".

## Qué significan los permisos

Cada plugin declara lo que puede hacer en un manifiesto. El panel de detalle lo muestra en frases sencillas:

- **Lee el sistema; no puede cambiar nada:** el plugin no tiene derechos de escritura.
- **Cambiar archivos en ...:** las carpetas en las que puede escribir, como `/etc/ibexwall/dns`.
- **Controlar servicios:** las unidades de systemd que puede iniciar, detener o reiniciar.
- **Establecer parámetros del kernel:** las claves sysctl que puede establecer.
- **Ejecutar programas:** las órdenes fijas que puede ejecutar, sin shell.
- **Añadir reglas de cortafuegos con su propio prefijo:** reglas en la tabla de IbexWall cuyos nombres empiezan por el prefijo del plugin.

El núcleo comprueba cada cambio propuesto frente a esta declaración al planificar y otra vez al aplicar. Una operación fuera de ella se rechaza.

## Aislamiento y firmas

Los plugins oficiales son un único programa firmado que systemd inicia una vez por plugin. Cada uno se ejecuta en su propia unidad aislada: un usuario dinámico, un sistema de solo lectura, solo las capacidades que enumera su manifiesto y sin red salvo que se declare. Con AppArmor o SELinux, los plugins quedan aún más confinados.

Cada manifiesto está firmado. El demonio se compila con la clave pública de la versión y rechaza un manifiesto que no se verifica, así que un paquete instalado ejecuta exactamente los plugins que trae. Un plugin local que añadas tú solo se considera de confianza mediante un paso explícito y lleva la etiqueta Local.
