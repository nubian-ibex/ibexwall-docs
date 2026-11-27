---
title: "Modelo de seguridad"
description: "Quién puede hacer qué en IbexWall, cómo se contiene a los plugins y de qué no protege."
sidebar:
  order: 4
---

IbexWall ejecuta un demonio como root, así que conviene saber exactamente en qué confía ese demonio y en qué no.

## Quién puede hacer qué

El demonio escucha en un socket Unix, `/run/ibexwall/core.sock`. Cualquier usuario local puede conectarse a él, pero cada método se comprueba mediante polkit, el mismo sistema que muestra la petición de contraseña en tu escritorio. Si polkit no puede responder, la petición se rechaza.

Una acción que necesita contraseña solo la pide cuando el programa que llama lo solicita. La aplicación de escritorio siempre lo hace, así que un cambio muestra el diálogo de contraseña de tu escritorio, y la respuesta se conserva unos minutos. `ibexctl` lo hace cuando se ejecuta en una terminal (`--no-ask-password` lo desactiva). El servidor MCP nunca lo hace: una sugerencia que deja sigue necesitando que una persona la apruebe en la aplicación. Sin un diálogo que mostrar, como por SSH, el cambio responde que se necesita una contraseña y no ocurre nada; usa allí `sudo ibexctl`.

Un administrador puede permitir que cuentas elegidas cambien IbexWall sin escribir una contraseña: añádelas al grupo `ibexwall-admins` (`sudo gpasswd -a NAME ibexwall-admins`). Una regla de polkit da a ese grupo todas las acciones de IbexWall excepto la del proveedor de políticas. El grupo viene vacío, así que nada cambia hasta que se añade a alguien, y quitar una cuenta le retira el acceso.

Las acciones de polkit que define IbexWall son:

- `com.ibexwall.read`: leer estado, hallazgos y eventos. Permitida para la sesión de escritorio activa.
- `com.ibexwall.plan`: simular un cambio. Permitida para la sesión de escritorio activa.
- `com.ibexwall.apply`: aplicar y confirmar cambios. Necesita contraseña de administrador.
- `com.ibexwall.rollback`: deshacer cambios. Necesita contraseña de administrador.
- `com.ibexwall.plugins.manage`: activar o desactivar plugins. Necesita contraseña de administrador.
- `com.ibexwall.apps.decide`: responder a una pregunta "quiere acceder a internet". Permitida para la sesión activa.
- `com.ibexwall.proposals.create`: crear una propuesta de cambio, para asistentes. Permitida para la sesión activa.
- `com.ibexwall.proposals.decide`: aprobar o rechazar una propuesta. Necesita contraseña de administrador.
- `com.ibexwall.export`: exportar configuración y datos. Permitida para la sesión activa.
- `com.ibexwall.policy.provider`: proporcionar la política de la organización. No se concede a los usuarios de escritorio.

Como la pregunta "quiere acceder" y la cola de propuestas están permitidas para la sesión activa, un asistente puede dejar una sugerencia, pero solo un administrador autenticado puede aprobarla.

## El grupo de asistentes

Los usuarios que ejecutan un asistente de IA se añaden al grupo `ibexwall-assistants`. Una regla de polkit da a ese grupo tres acciones: leer, planificar y crear propuestas. Nada más. Aplicar, revertir, gestionar plugins y decidir una propuesta siguen detrás de una contraseña. Quitar al usuario del grupo le retira el acceso. Los detalles están en [Conectar una IA](/es/guides/connect-an-ai/).

## Los plugins proponen, el núcleo ejecuta

Un plugin se ejecuta como un proceso propio, en una unidad aislada, y solo puede describir un cambio. El núcleo lo comprueba con el manifiesto firmado del plugin:

- Solo se pueden escribir archivos dentro de las carpetas indicadas, sin seguir enlaces simbólicos.
- Las órdenes se ejecutan con una lista fija de argumentos del manifiesto, sin shell y sin insertar texto del plugin.
- Los ajustes del kernel y los nombres de las reglas de cortafuegos se limitan a lo que enumera el manifiesto.

Las unidades de systemd de los plugins se generan a partir de sus manifiestos, nunca se toman del propio plugin. Un manifiesto manipulado no supera su firma y se rechaza.

## Confinamiento con AppArmor y SELinux

Además del aislamiento de systemd, IbexWall incluye políticas para los programas más expuestos a entradas no confiables.

- **Resolvedor:** sus propios directorios, el puerto 53 en bucle local, TLS saliente, sin ejecución de programas.
- **Servidor MCP:** sus propios directorios, el socket de control y un socket TCP a la escucha. No puede aplicar un cambio, y la política no lo permite.
- **Plugins:** leen el sistema, mantienen su propio socket y no escriben nada. AppArmor deniega explícitamente la lectura de `.ssh` y `.gnupg`.

El demonio solo está confinado con AppArmor, con un perfil generado a partir de los manifiestos de los plugins. Con SELinux permanece en el dominio de servicios del sistema, porque una política que enumerara cada archivo que puede reparar no añadiría protección que los planes, las instantáneas, polkit y los manifiestos no den ya.

Los perfiles de AppArmor los asocian las unidades, así que un programa que inicies tú, como un servidor MCP ejecutado por stdio por el cliente de un asistente, no está confinado. Arch no incluye ninguna política.

## De qué no protege

IbexWall no promete una protección total.

- **Un atacante que ya tiene root.** Root puede detener el demonio, editar el registro de auditoría y quitar la tabla del cortafuegos. IbexWall defiende la frontera entre los programas de tu usuario y el sistema, no frente al dueño del sistema.
- **Compromiso del kernel, acceso físico e implantes de firmware.** IbexWall informa sobre Secure Boot y la postura relacionada, pero no puede defenderse de ellos.
- **Evasiones de eBPF.** Como con cualquier cortafuegos de equipo, existen evasiones. IbexWall combina eBPF con nftables y documenta los límites.
- **Un cliente DNS con su propio resolvedor cifrado.** Una aplicación con su propio cliente DoH y un punto de acceso que IbexWall no conoce todavía puede saltarse el bloqueo a nivel de DNS.
- **Usuarios locales hostiles en una máquina compartida.** Las reglas de permisos suponen un único usuario de escritorio. El refuerzo de servidores multiusuario no está en la versión 1.0.
- **Un asistente engañoso.** Un modelo puede escribir una justificación convincente para un mal cambio. Por eso apruebas el plan, no las palabras.

Informa de una vulnerabilidad en privado mediante [GitHub Security Advisories](https://github.com/nubian-ibex/ibexwall/security/advisories/new).
