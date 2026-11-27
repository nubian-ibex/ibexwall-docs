---
title: "Desinstalar"
description: "Quita IbexWall, mira qué se deshace automáticamente y elimina lo que deja atrás."
sidebar:
  order: 6
---

Quitar IbexWall deshace lo que IbexWall cambió y conserva tus datos hasta que los purgues.

## Qué ocurre al quitarlo

Antes de que desaparezcan los archivos, el paquete deja de aceptar conexiones y ejecuta `ibexwalld --cleanup`. La limpieza:

- revierte todos los cambios aún en vigor, del más reciente al más antiguo, mediante la instantánea que tomó cada uno: ajustes del kernel, bloqueos de módulos, archivos drop-in, unidades, políticas de navegador y reglas de cortafuegos;
- elimina lo que quede de la tabla nftables de IbexWall (`table inet ibexwall`);
- nunca toca una tabla ni un archivo que no sean de IbexWall.

Después se detienen y deshabilitan las unidades.

Un cambio que no se puede deshacer se notifica y no detiene el resto, y la propia eliminación no falla. Un ajuste que no se puede deshacer hasta un reinicio (prohibir `kexec` es uno) sigue en vigor hasta que reinicies.

## Quitar los paquetes

Quita todo lo que instalaste.

### Fedora

```sh
sudo dnf remove ibexwall ibexwall-desktop ibexwall-mcp ibexwall-selinux
```

### Ubuntu y Debian

```sh
sudo apt remove ibexwall ibexwall-desktop ibexwall-mcp ibexwall-apparmor
```

Los perfiles de AppArmor se descargan y sus enlaces en `/etc/apparmor.d` se retiran con el paquete.

### Arch Linux

```sh
sudo pacman -R ibexwall-desktop ibexwall-mcp ibexwall
```

## Qué se queda

El estado de IbexWall permanece: su base de datos e instantáneas, la cadena de auditoría y tus ajustes en `/etc/ibexwall`. Así puedes reinstalar y continuar donde lo dejaste.

En Debian y Ubuntu, la purga lo elimina:

```sh
sudo apt purge ibexwall ibexwall-desktop ibexwall-mcp ibexwall-apparmor
```

Fedora y Arch no tienen purga. Para borrar los datos, elimina tú los directorios, después de que los paquetes hayan desaparecido:

```sh
sudo rm -rf /var/lib/ibexwall /var/lib/ibexwall-mcp /etc/ibexwall
```

:::caution
Esto borra definitivamente la cadena de auditoría y tus instantáneas. Si quieres un registro de lo que hizo IbexWall, copia antes `/var/lib/ibexwall`.
:::

Los paquetes no tocan tu carpeta personal. Si usaste un asistente de IA, el registro de sus llamadas está en `~/.local/state/ibexwall/mcp-audit.jsonl`; bórralo si ya no lo quieres.

## Comprobar que no queda nada

Tras una eliminación, la matriz de pruebas comprueba que no queda ninguna unidad, proceso, archivo ni ajuste del kernel de IbexWall. Puedes comprobarlo tú:

```sh
systemctl list-units 'ibexwall*'
sudo nft list tables
```

La segunda orden no debería mostrar `inet ibexwall`.
