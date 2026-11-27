---
title: "Cortafuegos y aplicaciones"
description: "Controla quién puede llegar a tu equipo y qué programas pueden conectarse a la red."
sidebar:
  order: 2
---

IbexWall tiene dos controles separados. **Cortafuegos** decide qué conexiones de otros equipos pueden entrar. **Aplicaciones y red** decide cuáles de tus programas pueden salir.

## El cortafuegos de entrada

La pantalla Cortafuegos trabaja a través del cortafuegos que tu sistema ya usa. Si firewalld o ufw está en ejecución, IbexWall le pide que haga el cambio, así que la regla también aparece en esa herramienta. La pantalla dice "Gestionado por firewalld" o "Gestionado por ufw". Si no hay ninguno de los dos, puede ofrecer su propia protección en `table inet ibexwall`.

Los controles del cortafuegos están desactivados al principio. La pantalla dice "Los controles del cortafuegos están desactivados" y un botón los activa. Leer el estado actual funciona de cualquier forma.

### El cortafuegos que instaló tu sistema está desactivado

Ubuntu trae ufw instalado y apagado, y algunos sistemas tienen firewalld instalado pero deshabilitado. La pantalla dice entonces "El cortafuegos está desactivado", con un interruptor que muestra el estado real del cortafuegos. IbexWall lo activa a través del propio gestor (`ufw enable`, o habilitando e iniciando `firewalld.service`), así que `ufw status` y `firewall-cmd --state` coinciden. Primero permite los servicios TCP que escuchan en todas las direcciones, para que una sesión SSH siga funcionando; desmarca "Mantener accesible lo que está escuchando" para omitirlo. Tienes la cuenta atrás habitual para mantener o deshacer el cambio, y al deshacerlo el gestor vuelve a apagarse.

Desde la línea de órdenes: `ibexctl plan net.firewall --set enable_manager=true`. Para apagar un ufw o firewalld en ejecución, planifica `disable_manager=true`; se rechaza pedir ambas cosas en un mismo plan, y también apagar la protección propia de IbexWall (deshaz el cambio que la activó).

Activar un cortafuegos mantiene todos los servicios TCP que escuchan en una dirección que no sea de bucle local, y siempre el puerto para el que está configurado sshd, para que una sesión remota siga funcionando. Un plan que además pida algo no válido, como un puerto superior a 65535, falla por completo en lugar de activar el cortafuegos y descartar la petición.

### Protección básica

Si nada está filtrando las conexiones entrantes, la pantalla muestra "El cortafuegos está desactivado" y ofrece **Activar la protección básica**. Rechaza las conexiones de otros equipos, excepto:

- las conexiones que tú iniciaste,
- el tráfico local,
- la configuración de red (DHCP, ICMP),
- los servicios que escuchan en este momento, si mantienes marcada la opción "Mantener accesible lo que está escuchando", para que tu sesión actual siga funcionando.

Las interfaces de contenedores y VPN no se tocan. Como esto puede afectar a tu red, aparece una cuenta atrás de confirmación después de aplicar.

### Puertos y servicios permitidos

Añade un puerto (de 1 a 65535, TCP o UDP) o un nombre de servicio (letras, dígitos, guiones y guiones bajos, por ejemplo `http`), y quítalos de las listas de puertos y servicios permitidos. Cada cambio es un plan que revisas y puedes deshacer.

La pantalla también muestra los programas que escuchan en todas las direcciones y las reglas que ha leído pero no edita.

Quitar el puerto o el servicio que usa tu servidor SSH, o cambiar al perfil Viaje, cortaría los nuevos inicios de sesión SSH, así que el plan se rechaza. Si de verdad es lo que quieres, añade `confirm_ssh_cut=true` al plan, por ejemplo `ibexctl plan net.firewall --set remove=22/tcp --set confirm_ssh_cut=true`; la cuenta atrás habitual lo sigue deshaciendo si pierdes la sesión.

Algunos sistemas ya permiten un intervalo entero. La zona de Fedora Workstation, por ejemplo, permite los puertos del 1025 al 65535, así que un puerto como el 9099 no necesita ninguna regla: IbexWall dice "already allowed by port 1025-65535/tcp" en lugar de añadirla, y la pantalla muestra el intervalo entre las reglas que no edita. Los puertos inferiores a 1025 son los que ahí necesitan una regla.

### Perfiles de red

Con firewalld, un perfil decide cuánto de este equipo puede ver una red: Casa, Trabajo, Pública o Viaje. Viaje no deja entrar nada sin ser pedido y también cierra SSH. IbexWall enumera tus redes, sugiere un perfil y avisa sobre las Wi-Fi abiertas. Los perfiles necesitan firewalld; con ufw o con la tabla propia de IbexWall no están disponibles.

Desde la línea de órdenes:

```sh
ibexctl firewall status
ibexctl firewall allow 8080/tcp
ibexctl firewall allow service:http --yes
ibexctl firewall deny 8080/tcp
ibexctl firewall profile
ibexctl firewall profile travel --yes
```

Sin `--yes`, la orden muestra el plan y no aplica nada.

## Control de red por programa

El monitor de conexiones observa qué programa se conecta a dónde. Se ejecuta después de la instalación. Si está apagado, la pantalla Aplicaciones y red dice "El monitor de conexiones está apagado" y ofrece **Activar el monitor de conexiones** (pide tu contraseña); `ibexctl apps monitor on` e `ibexctl apps monitor off` hacen lo mismo. Si lo apagas, sigue apagado después de las actualizaciones.

La pantalla Aplicaciones y red enumera los programas a partir de su primera conexión y muestra a dónde se conecta cada uno, con recuentos y horas. Cada programa tiene un modo:

- **Permitir:** acceso libre a internet.
- **Supervisar:** acceso libre, pero todo queda registrado.
- **Preguntar:** tú decides en cada destino nuevo.
- **Bloquear:** sin acceso a internet.

Un valor predeterminado se aplica a los programas sobre los que nadie ha decidido. Defínelo, y el de cualquier programa, desde la línea de órdenes:

```sh
ibexctl apps list
ibexctl apps default ask
ibexctl apps set APP_KEY block
```

Usa la clave que muestra `apps list`.

### Preguntar en la primera conexión

En el modo Preguntar, el primer paquete de una nueva conexión se retiene y aparece una pregunta: "PROGRAM quiere acceder a internet", con el destino, el programa y la dirección. Elige **Permitir** o **Bloquear**, y durante cuánto tiempo recordarlo: siempre para esta aplicación, solo para este destino o solo esta vez.

Si no respondes a tiempo (30 segundos de forma predeterminada), la conexión se permite. La cuenta atrás se muestra. También puedes responder con `ibexctl prompts list` e `ibexctl prompts answer ID allow --scope destination`.

Preguntar y Bloquear necesitan que el monitor de conexiones esté en ejecución. Preguntar no puede retener las conexiones de un contenedor, así que permítelas o bloquéalas. Si el monitor está apagado, la pantalla lo indica y no se bloquea nada.

### La notificación del agente

El agente de sesión, que se instala con el paquete de escritorio, muestra la pregunta como una notificación en tu escritorio. También te avisa de un portal cautivo, como se describe en [DNS seguro](/es/guides/secure-dns/).

Para las aplicaciones Flatpak, **Bloquear el acceso a la red** usa una anulación reversible de Flatpak. Funciona con las aplicaciones Flatpak instaladas para todo el sistema, no con las instalaciones de un solo usuario.

El interruptor siempre sigue al propio cortafuegos. Mientras está apagado, los controles de puertos, servicios y perfiles se ocultan, para que no se pueda cambiar nada sin un cortafuegos en ejecución. Activarlo o desactivarlo, como todo cambio, abre el panel de revisión: **Revisar** muestra exactamente qué cambiaría (todavía no cambia nada), **Aplicar** lo lleva a cabo y **Mantener** finaliza la cuenta atrás. Apagar un ufw o firewalld en ejecución es un cambio que puedes deshacer desde el Historial, lo que lo vuelve a activar. La protección nftables propia de IbexWall no tiene interruptor de apagado: deshaz el cambio que la activó.
