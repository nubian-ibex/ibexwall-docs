---
title: "Privacidad"
description: "IbexWall no tiene telemetría; esta página dice qué guarda, dónde y cómo puedes comprobarlo."
sidebar:
  order: 3
---

IbexWall no envía nada sobre ti a ninguna parte. No hay cuentas, ni analíticas, ni conexiones a servidores del proyecto. Algo sale de la máquina solo cuando tú lo pides, por ejemplo una consulta DNS que haces o una actualización de paquetes que ejecutas.

## Qué guarda el resolvedor

Cuando activas DNS seguro, el resolvedor ve cada nombre que consulta tu equipo. No anota esos nombres. Solo guarda contadores: dominios bloqueados por la lista, intentos de llegar a otros servidores DoH, consultas reenviadas cifradas y fallos del servidor ascendente. La pantalla DNS seguro los muestra bajo "Desde que se inició el resolvedor" y dice "Solo recuentos. IbexWall no registra qué dominios consultas."

El código se prueba para esto: una prueba verifica que el gestor de consultas no registra nombres.

## Qué guarda el monitor de conexiones

Aplicaciones y red registra qué programa se conectó a dónde, y cuántas veces. Guarda recuentos y horas, nunca lo que se envió. Todo lo que se muestra se queda en este equipo.

## Qué ve un asistente de IA

Un asistente que conectes solo ve lo que permiten sus alcances. Los nombres, direcciones, nombres de redes y carpetas personales se sustituyen por seudónimos estables antes de que la respuesta salga de IbexWall, y los plugins sensibles (el de VPN, por ejemplo) están cerrados a los asistentes de forma predeterminada. Consulta [Conectar una IA](/es/guides/connect-an-ai/).

## Dónde viven los datos

- `/var/lib/ibexwall`: el estado de IbexWall, incluida su base de datos, las instantáneas y la cadena de auditoría.
- `/etc/ibexwall`: tus ajustes, como la configuración de DNS seguro, los ajustes del cortafuegos y `mcp.toml`.
- `/run/ibexwall`: el socket de control, que se vuelve a crear en cada arranque.
- `/var/lib/ibexwall-mcp`: el directorio propio del servidor MCP.
- `~/.local/state/ibexwall/mcp-audit.jsonl`: el registro de lo que hizo el cliente de un asistente, en tu carpeta personal.

Desinstalar los conserva hasta que purgues. Consulta [Desinstalar](/es/guides/uninstall/).

## Qué cruza la red

Solo lo que tú elegiste activar:

- Consultas DNS cifradas al proveedor que elegiste, por TLS, HTTPS o QUIC.
- Descargas de listas de bloqueo para DNS seguro, solo por HTTPS.
- Consultas al gestor de paquetes que hacen algunos plugins, por ejemplo la comprobación de actualizaciones. El plugin de vulnerabilidades conocidas funciona sin conexión a partir de la caché del propio gestor de paquetes.
- Conexiones que tú abres al servidor MCP, si activas el acceso remoto. Habla únicamente TLS.

La regla detrás de esto es que nada sale de la máquina en claro. Una comprobación de la compilación falla ante una dirección `http://` sin cifrar en el código de producción, y ante cualquier servicio que escuche en la red más allá de los dos conocidos: el resolvedor en la dirección de bucle local `127.0.0.153` y el servidor MCP.

## Cómo comprobarlo tú

No tienes que creerlo sin más.

- El código está en [github.com/nubian-ibex/ibexwall](https://github.com/nubian-ibex/ibexwall). La protección que hace fallar la compilación es `xtask/src/egress.rs`.
- Mira a qué se conecta tu equipo. La pantalla **Aplicaciones y red** enumera las conexiones por programa, y tus propias herramientas (un registro del cortafuegos, o `ss -tp`) muestran el resto.
- Ejecuta `ibexctl audit verify` para confirmar que la cadena de auditoría está intacta.
- Lee los permisos de un plugin en **Plugins**. Ninguno de los plugins oficiales tiene acceso a la red.

:::note
Lo que haga un modelo de IA conectado con las respuestas que recibe queda fuera de IbexWall. Para cualquier cosa más allá de la postura, prefiere un modelo local.
:::
