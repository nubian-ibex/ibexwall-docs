---
title: "Instantáneas del sistema"
description: "Haz que snapper tome una instantánea del sistema alrededor de los cambios que conllevan riesgo."
sidebar:
  order: 9
---

:::note
Disponible desde la 0.6.0.
:::

IbexWall puede deshacer sus propios cambios, pero para eso la máquina tiene que seguir arrancando. Si usas [snapper](http://snapper.io/), IbexWall puede pedirle una instantánea del sistema antes de un cambio con riesgo, y otra después. Está desactivado hasta que lo actives.

## Lo que necesitas

- snapper instalado, con una configuración llamada `root` que cubra `/`. Normalmente necesita un sistema de archivos raíz Btrfs o LVM thin.
- IbexWall no configura snapper. Sigue la guía de tu distribución, por ejemplo `snapper -c root create-config /` en un sistema Btrfs adecuado.

## Activarlo

En la aplicación, abre **Ajustes** y usa **Instantáneas del sistema**. Donde no se pueden tomar instantáneas, la pantalla explica por qué y el interruptor permanece apagado. En la línea de órdenes:

```sh
ibexctl snapshots status
ibexctl snapshots on
```

## Qué cambios

Los cambios marcados con riesgo: los que tocan la red, el inicio de sesión o el arranque, y los que necesitan un reinicio para deshacerse. La revisión indica que antes se toma una instantánea. Los demás cambios no toman ninguna. Cuando una revisión contiene varios cambios, los que toman una instantánea se aplican primero, para que la instantánea sea anterior a todos ellos.

## Qué ocurre

1. IbexWall guarda su [archivo de ajustes](/es/guides/settings-file/) en `/etc/ibexwall/state-export.json`, para que la instantánea incluya lo que habías elegido.
2. snapper toma la primera instantánea. **Si falla, no se cambia nada** y se muestra el motivo.
3. Se aplica el cambio.
4. snapper toma la segunda instantánea, vinculada a la primera. Si esta falla, el cambio se queda aplicado y se te avisa.

El **Historial** muestra los números de las instantáneas. Ambas usan la limpieza `number` de snapper, así que tus límites de snapper deciden cuánto tiempo se conservan, y `snapper list` las muestra con la transacción de IbexWall en sus datos de usuario.

Si snapper deja de funcionar y necesitas aplicar un cambio, desactiva las instantáneas del sistema.

## Restaurar

IbexWall nunca restaura ni elimina una instantánea: usa snapper, siguiendo su documentación y la de tu distribución. Una restauración afecta a todo lo que hay en la instantánea, no solo a lo que cambió IbexWall. Para deshacer solo los cambios de IbexWall, usa el **Historial** o un [punto de restauración](/es/concepts/plans-and-rollback/).

## Timeshift

IbexWall no controla Timeshift. Si lo usas, toma una instantánea a mano antes de un cambio del que no estés seguro.
