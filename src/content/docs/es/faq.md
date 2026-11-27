---
title: "Preguntas frecuentes"
description: "Respuestas breves sobre qué hace IbexWall, qué guarda y cómo se comporta."
sidebar:
  order: 20
---

## ¿IbexWall envía datos a alguna parte?

No. No hay telemetría, ni cuenta, ni analíticas. Algo sale de la máquina solo si lo pides, como una consulta DNS cifrada o la descarga de una lista de bloqueo. Consulta [Privacidad](/es/concepts/privacy/).

## ¿Puede romper mi sistema?

Cualquier ajuste de seguridad puede romper algo, e IbexWall dice qué antes de que apliques. Cada cambio toma primero una instantánea y se puede deshacer desde el Historial. Los cambios que podrían cortar tu red se deshacen solos si no los confirmas. Consulta [Planes y reversión](/es/concepts/plans-and-rollback/).

## ¿Sustituye a mi cortafuegos?

No. Con firewalld o ufw en ejecución, IbexWall pide a esa herramienta que haga el cambio. Si no hay ninguno, puede ofrecer una protección básica en su propia tabla de nftables. Nunca edita los archivos de tu distribución ni las tablas de otro programa.

## ¿Necesito la línea de órdenes?

No. La ventana lo hace todo. `ibexctl` está para quienes prefieren la terminal o quieren scripts.

## ¿Qué distribuciones funcionan?

Fedora, Ubuntu 24.04 y 26.04, Debian y Arch Linux. Consulta [Instalar](/es/getting-started/install/).

## ¿Qué significa la puntuación?

Es un número sobre 100: el peso de las comprobaciones en orden, dividido entre el peso de las comprobaciones que aplican a tu equipo. Las comprobaciones que no se pueden evaluar no cuentan ni a favor ni en contra. Consulta [Primer arranque](/es/getting-started/first-run/).

## ¿Por qué mi puntuación muestra comprobaciones sin evaluar?

O bien el plugin que respalda una comprobación está desactivado, o tu sistema no le da a IbexWall la información. Activar más plugins evalúa más. Consulta [Plugins](/es/concepts/plugins/).

## ¿Es seguro dejar que se conecte un asistente de IA?

Un asistente puede leer tu estado y, si se lo permites, sugerir cambios. No puede aplicar, aprobar ni deshacer nada, y apruebas el plan en sí, no las palabras del asistente. Lo que permiten los alcances sigue yendo al modelo que conectaste. Consulta [Conectar una IA](/es/guides/connect-an-ai/).

## ¿Qué ocurre si el demonio falla?

La red sigue funcionando, porque IbexWall falla en abierto. En el siguiente arranque, un cambio que se estaba aplicando se revierte.

## ¿Me protege de un atacante que tiene root?

No. Un atacante con root puede desactivar IbexWall. Consulta el [Modelo de seguridad](/es/concepts/security-model/).

## ¿Qué idiomas habla la aplicación?

Inglés, portugués (Brasil), español, francés y alemán. Sigue el idioma de tu sistema a menos que elijas uno en Ajustes. Consulta [Traducir](/es/contributing/translating/) para añadir otro.

## ¿Funciona sin conexión?

Las comprobaciones sí. DNS seguro, las actualizaciones de listas de bloqueo y todo lo que sale al exterior necesitan conexión, y el plugin de vulnerabilidades conocidas funciona a partir de la caché del propio gestor de paquetes.

## ¿Mis cambios sobreviven a una actualización?

Sí. Los cambios ya hechos, tu Historial y tu cortafuegos se conservan. Consulta [Instalar](/es/getting-started/install/).

## ¿Qué pasa con mis datos si desinstalo?

Se quedan hasta que los purgues. Consulta [Desinstalar](/es/guides/uninstall/).

## ¿Es gratis?

Sí. IbexWall es software libre y de código abierto bajo la licencia GPL-3.0-or-later. El código está en [github.com/nubian-ibex/ibexwall](https://github.com/nubian-ibex/ibexwall).
