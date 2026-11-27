---
title: "Refuerzo"
description: "Elige ajustes recomendados del kernel, la red, el sistema de archivos y los módulos, revísalos y aplícalos en un solo plan."
sidebar:
  order: 1
---

La pantalla **Refuerzo** enumera 26 ajustes tomados de guías de seguridad publicadas, como la Linux Hardening Guide de madaidans, la documentación del kernel de Linux y las recomendaciones de la ANSSI para sistemas GNU/Linux. Para cada uno ves de dónde viene y qué puede romper. Marcas los que quieres, revisas el cambio y lo aplicas.

La parte superior de la pantalla te dice cuántos ya están aplicados, por ejemplo "2 de 26 ajustes recomendados ya están aplicados."

## Las áreas

Los ajustes se agrupan por área: Kernel, Memoria, Archivos y montajes y Red. Cada uno muestra un estado:

- **Aplicado:** el ajuste ya está como se recomienda.
- **Sin aplicar:** no lo está, y puedes marcarlo.
- **No se sabe:** IbexWall no pudo leer el valor actual.

La aplicación pasa por el plugin responsable del ajuste: Refuerzo del kernel (`system.sysctl`) para los parámetros del kernel, Módulos del kernel (`system.modules`) para los bloqueos de módulos y Montajes temporales (`system.mounts`) para `/tmp`.

## Niveles de riesgo

Cada ajuste lleva una de tres etiquetas:

- **Riesgo bajo:** sin efecto conocido en el uso normal.
- **Puede afectar a algunos programas:** un programa que usas puede comportarse de otra forma.
- **Puede romper cosas:** espera que algo deje de funcionar. Lee primero lo que puede romper.

Un ajuste que puede romper algo muestra una línea "Puede romper". Ejemplos de la lista:

- Desactivar los entornos aislados sin privilegios (user namespaces) detiene Flatpak, los entornos aislados de Chromium y Firefox, los contenedores sin root y muchas AppImages.
- Bloquear los sistemas de archivos de red o Bluetooth detiene todo lo que los usa.
- No ejecutar programas desde `/tmp` puede detener instaladores y herramientas que descomprimen ahí.
- Descartar los paquetes con una dirección de origen falsificada puede romper algunas VPN y máquinas con varias rutas de red.
- Ignorar los anuncios de router IPv6 puede detener IPv6 en la mayoría de las redes domésticas.
- Restringir eBPF a los administradores detiene las herramientas que cargan eBPF sin privilegios. El propio IbexWall no se ve afectado.

Un ajuste, prohibir la carga de otro kernel en funcionamiento (`kexec`), no se puede deshacer hasta el siguiente reinicio. Su descripción lo dice.

## Qué viene marcado

Cuando abres la pantalla, IbexWall marca los ajustes recomendados que todavía faltan, que son los marcados como riesgo bajo o solo "puede afectar a algunos programas" y que las guías aconsejan para la mayoría de los equipos. Quince de los 26 son recomendados en este sentido. Los otros once empiezan sin marcar, incluidos todos los etiquetados como "Puede romper cosas". Puedes marcar o desmarcar lo que quieras.

## Aplicar en un solo plan

1. Marca los ajustes que quieras.
2. Pulsa **Revisar el cambio**. IbexWall construye un único plan para todos. Una línea te recuerda cuántas de tus elecciones pueden afectar a programas que usas.
3. Lee la vista previa y las notas de "Qué puede afectar esto".
4. Pulsa **Aplicar**, con el número de ajustes en el botón, y aprueba con tu contraseña.
5. Si un cambio necesita confirmación, pulsa **Mantener los cambios**. Si no, se deshace al terminar la cuenta atrás.

Los ajustes que pertenecen a distintos plugins se aplican plugin por plugin. Si el cambio de un plugin no se mantiene, la pantalla dice "El cambio de ... no se mantuvo, así que no se aplicó el resto."

## Bloqueos de algo que está en uso

Bloquear los sistemas de archivos de red, los sistemas de archivos poco comunes o Bluetooth se rechaza mientras algo dependa de ellos: una entrada en `/etc/fstab` (una marcada como `noauto` no cuenta), un sistema de archivos montado ahora, o un teclado o ratón Bluetooth conectado. Bloquear un módulo NFS mientras `/home` es un montaje NFS haría que el siguiente arranque se detuviera en la consola de emergencia, así que el plan indica qué lo está usando. Si tienes la certeza, planifícalo con `confirm_in_use=true`, por ejemplo `ibexctl plan system.modules --set 'block=["bluetooth"]' --set confirm_in_use=true`.

## Desactivar las contraseñas de SSH

`ibexctl plan system.ssh --set password_auth=false` se rechaza a menos que alguna cuenta que pueda iniciar sesión tenga una clave autorizada, porque sin una no podrías volver a entrar. También desactiva el inicio de sesión keyboard-interactive, que seguiría pidiendo la contraseña. En Ubuntu y Debian, AppArmor impide que el plugin lea `~/.ssh`, así que no puede ver tus claves: comprueba a mano que una clave funciona y después añade `--set confirm_keys=true`.

## Deshacer

**Deshacer todo** revierte todo lo de esa aplicación. También puedes deshacer un solo cambio desde el [Historial](/es/concepts/plans-and-rollback/).

## Más sobre cada ajuste

El sitio web del proyecto describe cada ajuste, con sus fuentes, en [ibexwall.com/hardening](https://ibexwall.com/hardening/). Cada fila de la aplicación tiene además un enlace "Más sobre este ajuste".
