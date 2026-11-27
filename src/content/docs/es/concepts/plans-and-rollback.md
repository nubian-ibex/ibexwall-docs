---
title: "Planes y reversión"
description: "Cómo IbexWall planifica, aplica, confirma y deshace cada cambio."
sidebar:
  order: 1
---

Cada cambio que hace IbexWall pasa por los mismos pasos. Esto es lo que te permite probar un ajuste sin preocuparte por quedarte atascado con él.

## Puntos de restauración

Un punto de restauración es un nombre que das al estado actual: todo lo que IbexWall cambie después se puede deshacer de una vez, del más reciente al más antiguo. Crea uno antes de probar algo grande, con `ibexctl restore-point create NAME`, y vuelve atrás con `ibexctl restore-point go NAME` (la aplicación tiene la misma tarjeta en el Historial). Al volver atrás se muestran los cambios que se van a deshacer antes de hacerlo, y un fallo a mitad de camino se detiene y nombra el cambio, dejando el resto para reintentarlo.

## Los pasos

1. **Plan.** Un plugin describe un cambio, y el núcleo lo convierte en un plan: los archivos, unidades de systemd, ajustes del kernel o reglas de cortafuegos exactos, una vista previa de las diferencias y lo que podría romperse. Un plan no cambia nada. En la línea de órdenes es `ibexctl plan`, y la aplicación lo muestra como el primer paso, Revisar, del panel de revisión.
2. **Instantánea.** Antes de aplicar, el núcleo guarda lo que el cambio está a punto de tocar. Las pantallas lo llaman punto de restauración.
3. **Aprobación.** Tú apruebas el plan. Aplicar necesita derechos de administrador, así que el escritorio pide tu contraseña.
4. **Aplicación.** Solo el núcleo, el demonio que se ejecuta como root, aplica el cambio. Los plugins nunca lo hacen.
5. **Confirmación.** Algunos cambios podrían cortar tu red, como una regla de cortafuegos, DNS seguro o el modo de emergencia. En esos casos, IbexWall espera tu confirmación. El plazo predeterminado es de 60 segundos, y la pantalla muestra los segundos que quedan. Si no confirmas, el cambio se deshace solo.

En la línea de órdenes, un cambio que espera confirmación sale con el código 5 e imprime la orden para conservarlo:

```sh
ibexctl confirm TRANSACTION_ID
```

Puedes elegir otro plazo con `ibexctl apply PLAN_ID --confirm-timeout SECONDS`.

## Historial

El **Historial** enumera cada cambio, quién lo aprobó y su resultado:

- Aplicado y mantenido.
- Deshecho.
- Esperando confirmación.
- Falló (deshecho).

Cada entrada tiene un botón **Deshacer este cambio**. En la línea de órdenes, `ibexctl history` enumera las transacciones e `ibexctl rollback TRANSACTION_ID` deshace una.

## Qué restaura una reversión

Una reversión devuelve lo que contenía la instantánea, que es lo que tocó ese cambio: archivos y drop-ins, unidades, ajustes del kernel, bloqueos de módulos, políticas de navegador y las reglas de cortafuegos de IbexWall. Revertir varios cambios va del más reciente al más antiguo.

La instantánea solo contiene lo que cambió IbexWall, así que una reversión no puede apuntar a un archivo o una tabla que pertenezca a tu distribución o a otro programa.

IbexWall también se recupera solo. Si el demonio se interrumpe en mitad de una aplicación, el siguiente arranque revierte la transacción. Si un cambio falla a medias, se deshace.

## Qué no puede restaurar

No todo se puede deshacer, e IbexWall lo dice antes de que apliques.

- Algunos cambios solo se pueden deshacer tras un reinicio. Prohibir la carga de otro kernel es uno: el plan advierte "Esto no se puede deshacer hasta que se reinicie el equipo."
- Los cambios que no se pueden deshacer en absoluto llevan una advertencia y necesitan un consentimiento adicional. Quedan fuera de la promesa de que todo es reversible, y el asistente de IA nunca puede proponerlos.
- Lo que haces fuera de IbexWall, como instalar un paquete tú mismo, no está en ninguna instantánea.

## La cadena de auditoría

IbexWall mantiene un registro de auditoría de los cambios en el que cada entrada incluye un hash de la anterior. Si se elimina o edita una línea, la cadena se rompe. Compruébala con:

```sh
ibexctl audit verify
```

Imprime `audit chain valid (N entries)` o dice dónde está rota la cadena. Cada entrada indica quién actuó (tu usuario, el cliente de un asistente o el propio IbexWall), el resumen criptográfico del plan y el resultado.

:::caution
La cadena detecta la manipulación; no la impide. Alguien con root en tu máquina todavía puede truncar el registro. Consulta el [Modelo de seguridad](/es/concepts/security-model/).
:::
