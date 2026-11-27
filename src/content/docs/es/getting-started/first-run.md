---
title: "Primer arranque"
description: "Abre IbexWall, lee la puntuación y haz tu primer cambio con seguridad."
sidebar:
  order: 2
---

## Abrir la aplicación

Abre **IbexWall** desde el menú de aplicaciones. La ventana muestra una barra lateral con Resumen, Plugins, Postura del sistema, Historial y Ajustes, además de las pantallas de DNS seguro, Aplicaciones y red, Cortafuegos, Refuerzo, el asistente de IA y Conectar una IA. La línea de la parte inferior de la barra lateral permanece a la vista y te indica el estado del servicio: "Protección activa" cuando la postura del sistema es buena, "Servicio en ejecución" cuando todavía no lo es, y así hasta "El servicio no responde".

La primera vez que abres la aplicación, una breve bienvenida explica cómo funciona la petición de contraseña, ejecuta una primera comprobación, ofrece activar las protecciones recomendadas con una sola contraseña, enumera los programas que algunas protecciones aún necesitan (con la orden para instalarlos) y menciona qué cambia en un equipo gestionado por tu organización. Ajustes puede volver a mostrarla.

Si la ventana dice que no puede contactar con el servicio de IbexWall, no se pierde nada: tus protecciones siguen funcionando, la ventana simplemente no puede leer su estado. Consulta [Solución de problemas](/es/guides/troubleshooting/).

## La puntuación

El Resumen se abre con "Vamos a revisar tu equipo" hasta que se haya ejecutado una comprobación. Pulsa **Comprobar ahora**. La comprobación solo lee tu sistema y no cambia nada.

La puntuación es un número sobre 100. Cada comprobación tiene un peso que depende de su gravedad (Info, Baja, Media, Alta o Crítica). La puntuación es la suma de los pesos de las comprobaciones en orden, dividida entre los pesos de las comprobaciones que aplican a este equipo.

Debajo de la puntuación, unas tarjetas agrupan los resultados: Arranque seguro, Disco cifrado, Cortafuegos, Límites de programas, Acceso de administrador, Exposición de red y Actualizaciones y firmware.

## Sin evaluar

Una comprobación puede estar **Aún sin evaluar** o **No aplica aquí**. La primera significa que IbexWall todavía no puede juzgarla, por ejemplo porque el plugin que la respalda está desactivado o el sistema no ofrece la información. La segunda significa que la comprobación no tiene sentido en este equipo.

Ninguna cuenta a favor ni en contra de tu puntuación. El Resumen te dice cuántas comprobaciones no se pueden evaluar. Puedes activar más plugins para evaluar más; consulta [Plugins](/es/concepts/plugins/).

## Postura del sistema

Abre **Postura del sistema** para ver cada comprobación, qué significa y cuánto vale. Cada comprobación muestra su estado (En orden, Atención, No aplica aquí o Aún sin evaluar), su gravedad y una recomendación cuando algo necesita atención. La misma página explica cómo se calcula la puntuación.

## Haz tu primer cambio

Elige una recomendación pequeña y de bajo riesgo. Como ejemplo, toma un ajuste de [Refuerzo](/es/guides/hardening/).

1. **Elige.** Marca los ajustes que quieras, o elige el cambio en su pantalla. Una barra en la parte inferior de la ventana muestra cuántos cambios están listos, por ejemplo "3 cambios listos". Todavía no ha cambiado nada.
2. **Revisa.** Pulsa **Revisar y aplicar**. Se abre un panel a la derecha con tres pasos numerados: Revisar, Aplicar y Mantener. Revisar enumera los archivos, unidades o reglas de cortafuegos exactos que toca el cambio, la vista previa de las diferencias y "Qué puede afectar esto". Antes de cambiar nada se crea un punto de restauración. Pulsa **Cerrar** para salir sin cambiar nada.
3. **Aplica.** Pulsa **Aplicar**. El sistema pide tu contraseña mediante el diálogo habitual del escritorio, porque aplicar necesita un administrador.
4. **Mantén.** Si el cambio podría afectar a tu red, el panel hace una cuenta atrás. Pulsa **Mantener cambios** para conservarlos. Si no haces nada, se deshacen automáticamente.
5. **Deshaz.** Abre el **Historial**. Cada cambio aparece con quién lo aprobó y qué ocurrió. Pulsa **Deshacer este cambio** para volver atrás.

Puedes probar los mismos pasos en la línea de órdenes. Este ejemplo abre un puerto en un equipo que ya ejecuta firewalld o ufw:

```sh
ibexctl plan net.firewall --set allow=8080/tcp
ibexctl apply PLAN_ID
ibexctl history
ibexctl rollback TRANSACTION_ID
```

:::tip
Vuelve a ejecutar **Comprobar ahora** después de un cambio. La puntuación se actualiza y el hallazgo que corregiste desaparece de la lista.
:::

Lee [Planes y reversión](/es/concepts/plans-and-rollback/) para tener la imagen completa de qué se guarda y qué restaura al deshacer.
