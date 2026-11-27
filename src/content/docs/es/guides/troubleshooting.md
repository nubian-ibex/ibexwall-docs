---
title: "Solución de problemas"
description: "Qué comprobar cuando IbexWall no responde, un plugin falla, un cambio se deshace o la red se detiene."
sidebar:
  order: 7
---

## El demonio no responde

La ventana dice "No se puede contactar con el servicio de IbexWall", o `ibexctl` imprime `cannot reach ibexwalld at /run/ibexwall/core.sock`. Tus protecciones siguen funcionando: la ventana simplemente no puede leer su estado.

```sh
systemctl status ibexwalld.socket ibexwalld.service
journalctl -u ibexwalld -b
```

El socket debe estar activo. El demonio lo inicia el socket la primera vez que algo se conecta, así que `ibexctl status` lo arrancará. Si el socket no está activo, inícialo con `sudo systemctl start ibexwalld.socket`. Si el demonio no consigue arrancar, el journal dice por qué.

Si el mensaje es "Se necesita permiso", tu cuenta no tiene permiso para leer esta información. Pide a un administrador que permita la acción de polkit que nombra el mensaje.

## Ningún nombre se resuelve tras cambiar la configuración de DNS

Si el equipo dejó de usar la configuración de DNS a la que se aplicó DNS seguro (systemd-resolved quitado o desactivado, `/etc/resolv.conf` sustituido), el bloqueo del DNS sin cifrar permanece y puede que nada responda. Deshaz los cambios de DNS seguro, del más reciente al más antiguo, en el **Historial** o en la línea de órdenes:

```sh
ibexctl history
sudo ibexctl rollback TRANSACTION_ID
```

Desde la 0.7.0, la pantalla DNS seguro informa de este estado, incluso justo después de un reinicio. En versiones anteriores puede mostrar el último resultado previo al cambio hasta que pulses **Comprobar ahora**. Deshacer puede volver a activar systemd-resolved, porque ese era su estado cuando se aplicó el cambio.

## La ventana se abre en blanco

En algunas configuraciones gráficas, la vista web que dibuja la ventana no muestra nada. En máquinas virtuales VMware y VirtualBox con sesión X11, IbexWall lo resuelve por sí solo desde la 0.6.0. En otros casos, o en una versión anterior, inícialo con el renderizador de WebKitGTK que lo provoca desactivado:

```sh
WEBKIT_DISABLE_DMABUF_RENDERER=1 ibexwall-desktop
```

Si eso ayuda, informa de cuál es tu adaptador gráfico. La [página de Tauri sobre problemas gráficos en Linux](https://v2.tauri.app/develop/debug/linux-graphics/) enumera otras soluciones alternativas.

## Un cambio pide contraseña, o falla sin pedirla

Activar un plugin, cambiar el cortafuegos o el DNS y deshacer un cambio necesitan un administrador del equipo. La aplicación muestra "Esperando autorización" y tu escritorio muestra su diálogo de contraseña; escribe ahí tu contraseña. Si el diálogo está detrás de otra ventana, búscalo en la barra de tareas.

- "El cambio no fue autorizado": la contraseña era incorrecta, se cerró el diálogo o tu cuenta no es de administrador. Pide ayuda a un administrador, o que uno escriba su contraseña.
- "no se pudo mostrar ninguna ventana de contraseña": no hay ningún agente de autenticación en ejecución en tu sesión. Es el caso por SSH, en una consola de texto y con algunos gestores de ventanas mínimos. Ejecuta el cambio con `sudo ibexctl`, o inicia un agente de polkit junto a tu gestor de ventanas.
- `ibexctl` imprime `AuthenticationRequired`: se ejecutó sin terminal o con `--no-ask-password`. Ejecútalo en una terminal, o con `sudo`.

## Un plugin muestra un error

Un plugin que deja de responder se reinicia y se marca como degradado. `ibexctl status` enumera lo que está degradado. Cada plugin se ejecuta como su propia unidad:

```sh
systemctl status ibexwall-plugin-dns.service
journalctl -u ibexwall-plugin-dns -b
```

Sustituye `dns` por el nombre corto del plugin (`net.dns` es `ibexwall-plugin-dns`). Un plugin que "No es compatible con este sistema" no se aplica a tu distribución. Si un plugin se rechaza porque la firma de su manifiesto no se verifica, los archivos del paquete se modificaron; reinstala el paquete y [verifica tu descarga](/reference/release-verification/).

Los plugins que dependen de herramientas externas (ClamAV, nmap, Lynis y otras) informan de que falta la herramienta hasta que la instales.

## Se deshizo un cambio

Abre el **Historial**. "Deshecho" significa que tú o un tiempo de espera lo revertisteis. "Falló (deshecho)" significa que la aplicación no terminó, así que IbexWall dejó todo como estaba. Un cambio que podía afectar a tu red y no se confirmó a tiempo se deshace solo; es así por diseño. Vuelve a aplicarlo y pulsa **Mantener cambios** antes de que termine la cuenta atrás.

## Has perdido la red

Los cambios que pueden cortar la red (reglas de cortafuegos, DNS seguro, modo de emergencia) se revierten solos si no los confirmas, de forma predeterminada al cabo de 60 segundos. Espera a que termine la cuenta atrás. Si no puedes usar la ventana, `ibexctl history` e `ibexctl rollback TRANSACTION_ID` funcionan desde una terminal.

Si muere el propio demonio, IbexWall falla en abierto: la red sigue funcionando. Si el resolvedor de DNS seguro falla tres veces en 60 segundos, un mecanismo de seguridad restaura el resolvedor del sistema. Si estás en la red de un hotel o un aeropuerto, consulta los pasos para portales cautivos en [DNS seguro](/es/guides/secure-dns/).

## Denegación de SELinux o AppArmor

En Fedora, busca las denegaciones con:

```sh
sudo ausearch -m avc -ts recent
```

En Ubuntu y Debian:

```sh
sudo journalctl -k | grep -i apparmor
```

Las políticas se ejercitaron sin ninguna denegación en toda la carga de trabajo, así que una denegación merece un informe de error. Incluye la línea. Para descartar la política, puedes quitar `ibexwall-selinux` o `ibexwall-apparmor`; el resto de IbexWall sigue funcionando.

## Dónde están los registros

- `journalctl -u ibexwalld`: el demonio.
- `journalctl -u ibexwall-plugin-NAME`: un plugin.
- `journalctl -u ibexwall-dns`: el resolvedor de DNS seguro.
- `journalctl -u ibexwall-monitor`: el monitor de conexiones.
- `journalctl -u ibexwall-mcp`: el servidor MCP.
- `journalctl --user -u ibexwall-agent`: el agente de sesión que muestra las notificaciones.

Los registros de IbexWall no contienen secretos ni nombres consultados en el DNS.

## Informar de un problema

Abre una incidencia en [github.com/nubian-ibex/ibexwall/issues](https://github.com/nubian-ibex/ibexwall/issues) con:

- la salida de `ibexctl status`,
- tu distribución y su versión,
- qué hiciste, qué esperabas y qué ocurrió,
- las líneas relevantes del journal.

Revisa primero lo que pegas. Elimina las claves de acceso (`ibx_...`), los perfiles de VPN y las claves privadas, y cualquier cosa con tu nombre o direcciones que quieras mantener en privado. IbexWall oculta los archivos privados en las vistas previas, pero el historial de tu terminal te toca revisarlo a ti.

Para informar de un problema de seguridad, no abras una incidencia pública. Usa [GitHub Security Advisories](https://github.com/nubian-ibex/ibexwall/security/advisories/new).
