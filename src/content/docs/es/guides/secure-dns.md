---
title: "DNS seguro"
description: "Cifra tus consultas DNS, bloquea dominios de rastreadores y malware, e impide que los navegadores lo eludan."
sidebar:
  order: 3
---

Tu equipo pide a un servidor DNS que convierta nombres en direcciones, normalmente el que ofrece tu red, y ese servidor puede ver y cambiar las respuestas. DNS seguro ejecuta un pequeño resolvedor en tu equipo que envía esas consultas a un proveedor por una conexión cifrada.

DNS seguro funciona con systemd-resolved y, desde la 0.7.0, con NetworkManager escribiendo él solo `/etc/resolv.conf`. En otras configuraciones no se puede aplicar nada, y la pantalla lo dice antes de que elijas nada.

:::caution
Mientras DNS seguro esté aplicado, no cambies la forma en que el equipo gestiona el DNS: por ejemplo, no quites ni desactives systemd-resolved, ni sustituyas `/etc/resolv.conf`. Deshaz primero los cambios de DNS seguro en el **Historial**. De lo contrario, el bloqueo del DNS sin cifrar permanece y puede que no se resuelva ningún nombre. Desde la 0.7.0, la pantalla lo dice y te lleva al Historial.
:::

## Con NetworkManager y sin systemd-resolved

Algunas distribuciones, entre ellas EndeavourOS, dejan que NetworkManager escriba él mismo `/etc/resolv.conf`. En ese caso, IbexWall añade un único archivo propio, `/etc/NetworkManager/conf.d/50-ibexwall-dns.conf`, con un [ajuste global de DNS](https://networkmanager.dev/docs/api/latest/NetworkManager.conf.html) que dirige todo el sistema al resolvedor local, y pide a NetworkManager que vuelva a leerlo. Deshacer el cambio, el mecanismo de seguridad y la eliminación de IbexWall borran el archivo y restauran el comportamiento anterior.

Mientras DNS seguro esté activado ahí, no se usan los servidores DNS ni los dominios de búsqueda que ofrecen tus redes y VPN. Para los nombres internos, añade una ruta de DNS dividido en [Servidores propios](#tus-propios-servidores-dns-y-los-de-empresas) y escribe los nombres completos.

IbexWall se niega, y dice por qué, cuando el archivo no tendría efecto o chocaría con otro ajuste:

- NetworkManager no escribe `/etc/resolv.conf` (es un archivo que mantienes tú, o un enlace a otra cosa);
- `dns=` tiene cualquier valor distinto de `default`, incluido `dnsmasq`;
- `rc-manager=` entrega `/etc/resolv.conf` a otra herramienta o lo deja sin gestionar;
- ya existe otro ajuste global de DNS.

## Activarlo

Abre **DNS seguro**. El estado dice "El DNS seguro está desactivado". Activa el plugin en la parte superior de la pantalla y luego elige tus ajustes en las pestañas: **Proveedor**, **Listas de bloqueo**, **Protección** y **Servidores propios**. Un punto en una pestaña significa que contiene un cambio que no has aplicado. Los cambios de todas las pestañas se suman en la barra inferior ("2 cambios listos"); pulsa **Revisar y aplicar** para ver el plan, aplicarlo y mantenerlo. Nada cambia hasta que apliques, y el cambio puede afectar a tu red, así que aparece una cuenta atrás para mantenerlo o deshacerlo.

Cuando funciona, el estado dice "Tus consultas DNS están cifradas".

### Elegir un proveedor

- **Quad9:** no registra las direcciones IP de los usuarios.
- **Cloudflare:** trunca las direcciones IP y las elimina en 25 horas.
- **AdGuard DNS:** no procesa datos personales, solo estadísticas generales de uso.
- **DNS4EU (protector):** consulta la documentación de privacidad del proveedor.

Cada uno muestra su jurisdicción. Lee la política del propio proveedor antes de fiarte de estos resúmenes.

### Elegir cómo se cifran las consultas

Se recomienda DNS sobre TLS. También se ofrecen DNS sobre HTTPS, DNS sobre HTTPS con HTTP/3 y DNS sobre QUIC.

### Bloqueo

Elige una lista de bloqueo, o Ninguna: HaGeZi (Light, Normal, Pro, Pro++, Ultimate), OISD (small, big) o StevenBlack unified hosts. HaGeZi Pro es la que recomiendan sus autores; Ultimate puede romper sitios. La pantalla parte de lo que está aplicado ahora, así que después de un cambio ves el proveedor y la lista que elegiste. Las listas se guardan en `/var/lib/ibexwall-dns/blocklists`, se descargan por HTTPS, se comprueban nombre por nombre y se sustituyen en un solo paso, así que una descarga que falla o viene vacía nunca reemplaza una lista que funciona.

### Rechazar DNS sin cifrar

Cuando está activado, los programas no pueden enviar consultas DNS en claro (puerto 53) ni DoT (puerto 853) esquivando DNS seguro. El bucle local sigue abierto. DNS sobre HTTPS en el puerto 443 no se puede bloquear en bloque, así que IbexWall también rechaza en el resolvedor los puntos de acceso DoH conocidos.

### Impedir que los navegadores lo eludan

Con tu aprobación, IbexWall escribe la política de navegador que impide que Firefox, Chrome, Chromium, Brave y Edge usen sus propios servidores DoH. Solo se tocan los navegadores instalados en este equipo, y al deshacer el cambio se elimina la política.

## Portales cautivos

Las páginas de inicio de sesión de hoteles y aeropuertos a menudo bloquean la conexión cifrada, así que puede que la página no se cargue. IbexWall detecta el portal y el agente muestra una notificación con los pasos: desactiva "Rechazar DNS sin cifrar", inicia sesión y vuelve a activarlo. IbexWall nunca retira la protección por sí mismo, así que un portal falso no puede debilitar tu equipo.

## Tus propios servidores DNS y los de empresas

Elige **Usar mis propios servidores en lugar de un proveedor** para usar tu router, el servidor de tu empresa o el de tu VPN. Indica el primer servidor como una dirección IP, un segundo opcional y cómo se accede a él: cifrado (DNS sobre TLS, con el nombre de su certificado) o, para un servidor de tu propia red, sin cifrado. IbexWall rechaza el DNS sin cifrar hacia una dirección pública y te avisa cuando un servidor local recibe consultas sin cifrar.

Para el **DNS dividido** (split DNS), enumera los dominios internos (por ejemplo los de tu empresa) y el servidor que responde por ellos. Esos nombres van a ese servidor; todo lo demás usa los servidores de arriba.

Si tu red ofrece sus propios servidores DNS, la pantalla los enumera y no hace nada con ellos hasta que elijas uno.

## Un dnscrypt-proxy ya existente

Si tus consultas ya salen cifradas del equipo a través de dnscrypt-proxy, IbexWall lo reconoce por su configuración y por systemd, lo indica y no lo toca. Si está en ejecución pero tu sistema no lo usa, IbexWall te lo dice y no sugiere nada.

## Comprobar que funciona

La pantalla muestra contadores desde que se inició el resolvedor: dominios bloqueados por la lista, intentos de llegar a otros servidores DoH, consultas reenviadas cifradas y fallos del servidor ascendente. Solo registra recuentos, nunca qué dominios consultas. `resolvectl status` muestra qué servidor usa tu sistema; solo con NetworkManager, `/etc/resolv.conf` incluye `127.0.0.153`.

Si el resolvedor muere, se reinicia. Tras tres fallos en 60 segundos, un mecanismo de seguridad retira la imposición y restaura el resolvedor del sistema, para que sigas teniendo resolución de nombres. Un cambio que no se confirma a tiempo también se deshace.

## Desactivarlo

Deshaz desde el [Historial](/es/concepts/plans-and-rollback/) el cambio que lo activó. Eso elimina los archivos que añadió IbexWall y restaura el resolvedor del sistema. El interruptor de la parte superior de la pantalla activa o desactiva el propio plugin de DNS seguro; deshaz primero el cambio, para que el sistema vuelva a su estado antes de que el plugin se detenga.
