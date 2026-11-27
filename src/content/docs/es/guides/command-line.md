---
title: "La línea de órdenes"
description: "Usa ibexctl para comprobar, planificar, aplicar y deshacer cambios desde una terminal."
sidebar:
  order: 5
---

`ibexctl` es la línea de órdenes de IbexWall. Hace lo mismo que la ventana, a través del mismo demonio y las mismas comprobaciones de polkit, así que un cambio sigue necesitando un plan y la aprobación de un administrador. Viene con el paquete `ibexwall`.

Añade `--json` a cualquier orden para obtener una salida legible por máquinas:

```sh
ibexctl --json status
```

## Estado y comprobaciones

```sh
ibexctl status
ibexctl check
ibexctl check system.posture
ibexctl findings
ibexctl findings --plugin net.dns
```

`status` muestra la versión del demonio, la distribución, el kernel y si hay algo degradado. `check` ejecuta las comprobaciones de todos los plugins activados, o de uno solo, y enumera los hallazgos. `findings` enumera lo encontrado la última vez sin ejecutar nada.

## Plugins

```sh
ibexctl plugins list
ibexctl plugins info system.hardening
ibexctl plugins enable net.dns
ibexctl plugins disable net.dns
```

Consulta [Plugins](/es/concepts/plugins/) para ver los identificadores.

## Planificar, aplicar, confirmar, deshacer

```sh
ibexctl plan net.firewall --set allow=8080/tcp
ibexctl apply PLAN_ID
ibexctl apply PLAN_ID --confirm-timeout 90
ibexctl confirm TRANSACTION_ID
ibexctl history
ibexctl rollback TRANSACTION_ID
```

`plan` construye una vista previa e imprime un id de plan; `--set KEY=VALUE` pasa un ajuste al plugin, y `--set-file KEY=PATH` lee un ajuste de un archivo de texto (hasta 64 KiB). Cuando un cambio podría cortar la red, `apply` termina con "applied; awaiting confirmation" y sale con el código 5: ejecuta `ibexctl confirm` para conservarlo, o espera a que se deshaga. Consulta [Planes y reversión](/es/concepts/plans-and-rollback/).

```sh
ibexctl audit verify
ibexctl events
ibexctl events --follow
```

`audit verify` comprueba la cadena de auditoría. `events` muestra los sucesos recientes, y `--follow` transmite los nuevos a medida que llegan.

## Cortafuegos y aplicaciones

```sh
ibexctl firewall status
ibexctl firewall allow service:http --yes
ibexctl firewall deny 8080/tcp
ibexctl firewall profile travel
ibexctl apps list
ibexctl apps info APP_KEY
ibexctl apps default ask
ibexctl apps set APP_KEY block
ibexctl prompts list
ibexctl prompts answer ID allow --scope always
```

Las órdenes del cortafuegos muestran el plan a menos que añadas `--yes`. Los perfiles necesitan firewalld. Consulta [Cortafuegos y aplicaciones](/es/guides/firewall-and-apps/).

## Asistentes

```sh
ibexctl mcp config claude-code --with-proposals
ibexctl mcp token --name "work laptop" --preset plan --expires 2027-01-31
ibexctl proposals list --status pending
ibexctl proposals show ID
ibexctl proposals approve ID
ibexctl proposals reject ID
```

`mcp config` admite `claude-code`, `opencode` o `vscode`. Consulta [Conectar una IA](/es/guides/connect-an-ai/).

## Códigos de salida

- `0`: hecho.
- `1`: un error. Si no se puede contactar con el demonio, el mensaje indica el socket.
- `2`: uso incorrecto.
- `3`: permiso denegado.
- `4`: bloqueado por una política de la organización.
- `5`: aplicado y a la espera de tu confirmación.
- `10`: `check` encontró algo.

El código 10 permite usar `ibexctl check` en un script que deba fallar cuando una comprobación falla.

## La interfaz de terminal

```sh
ibexctl tui
```

Esto abre una interfaz interactiva en la terminal. Habla con el mismo demonio, así que funciona por SSH o sin escritorio.
