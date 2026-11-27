---
title: "Conformidad"
description: "Informa de qué controles técnicos de un marco cumple esta máquina, cuáles no y cuáles necesitan a una persona."
sidebar:
  order: 2
---

La pantalla **Conformidad** responde a una pregunta por marco: cuáles de sus controles técnicos cumple esta máquina ahora mismo, cuáles no y cuáles no puede decidir un programa.

Conformidad significa que los controles técnicos mapeados se cumplen en esta máquina. Nunca es una certificación. La certificación procede de una auditoría independiente, que además abarca procesos, personas y un alcance que ningún programa ejecutado en un solo equipo puede ver. Todas las pantallas y todas las exportaciones lo dicen.

## Estados de los controles

Cada control de un marco queda en uno de seis estados:

- **Conforme:** todas las comprobaciones requeridas se superaron y están actualizadas.
- **No conforme:** al menos una comprobación requerida falló.
- **No evaluado:** una comprobación requerida falta, está desactualizada o se desconoce. Esto nunca cuenta como superado.
- **Requiere atestación:** el control es organizativo, así que un programa no puede decidirlo. Una persona registra una declaración, un responsable y una caducidad.
- **No aplicable:** todas las comprobaciones requeridas lo indican.
- **Con excepción:** un riesgo que un responsable identificado aceptó, con una fecha de caducidad. Se muestra aparte y nunca cuenta como conforme. Una excepción caducada vuelve al estado real.

Un marco muestra el recuento de cada estado, nunca un único porcentaje que oculte los grupos sin evaluar y de atestación.

## Cómo funciona

Un perfil mapea un marco a las comprobaciones que el producto ya ejecuta. El núcleo evalúa los resultados almacenados de las comprobaciones frente al perfil, las atestaciones y las excepciones. No produce ningún efecto nuevo en el sistema: un control fallido solo enlaza con el plan del plugin responsable de él, y ese plan pasa por la revisión, la instantánea, la aprobación y la reversión habituales.

Lo desconocido nunca cuenta como superado. Una comprobación que no se ejecutó, que no pudo leer su entrada o que es más antigua que el límite de vigencia deja su control sin evaluar. Los textos con licencia nunca se copian: cada control tiene la redacción propia de IbexWall, el número de referencia, una URL y la fecha en que se consultó.

## Los marcos de la primera versión

Cada marco se describe, con sus límites expuestos con honestidad, en el sitio del proyecto, en [ibexwall.com/compliance](https://ibexwall.com/compliance/).

- **IbexWall Baseline** es el conjunto recomendado por el propio proyecto, mapeado directamente a las comprobaciones. No contiene texto con licencia y es el predeterminado que la aplicación muestra primero.
- **LGPD (Lei 13.709/2018)** mapea el artículo 46, con el art. 6 VII y el art. 49. La ley no nombra ningún control técnico, así que este mapeo es la lectura de IbexWall, declarada con claridad.
- **CMN 4.893/2021**, modificada por la CMN 5.274/2025, mapea el artículo 3, párrafo 2, ampliado a 14 elementos por la modificación. Nueve elementos están automatizados; los otros cinco son organizativos y llevan un control de atestación.
- **NIST SP 800-53 Rev. 5** y **NIST SP 800-171 Rev. 3** mapean el subconjunto del equipo. Ambos son públicos, y NIST publica los catálogos en OSCAL.
- **ISO/IEC 27001:2022** mapea los controles del tema 8 del Anexo A que un equipo puede demostrar, solo por número y título.

Los CIS Benchmarks no se mapean de forma nativa: la página de certificación del CIS indica que un producto que incorpora un Benchmark necesita la certificación del CIS antes de cualquier venta, distribución o comercialización. Ejecutar el contenido OpenSCAP de la distribución sigue siendo posible por decisión tuya. DISA STIG, ANSSI-BP-028 y otros contenidos OpenSCAP se alcanzan mediante `system.openscap`, no los mapea IbexWall.

## Atestación y excepciones

Los controles organizativos necesitan a una persona. En el control, registra una declaración, un responsable y una fecha de caducidad. El estado pasa a conforme mientras la atestación esté vigente y vuelve a requerir atestación cuando caduca.

Una excepción registra un riesgo aceptado con un responsable y una caducidad. Se muestra aparte y nunca cuenta como conforme.

## Exportar

Desde la línea de órdenes, `ibexctl compliance export "IbexWall Baseline"` escribe un informe firmado; `--format csv` y `--format oscal` entregan la misma evidencia en CSV y en OSCAL Assessment Results. El informe firmado lleva la fecha, la versión del perfil, el estado de cada control, los resultados en bruto de las comprobaciones, las atestaciones y la cabeza de la cadena de auditoría, y se sella con una clave del dispositivo, de modo que una copia manipulada no supera la verificación.

## La línea de órdenes

```sh
ibexctl compliance list
ibexctl compliance show "IbexWall Baseline"
ibexctl compliance export "IbexWall Baseline"
```

Los perfiles son archivos YAML en `/usr/lib/ibexwall/profiles`; los archivos de un operador en `/etc/ibexwall/profiles` prevalecen sobre los incluidos con el mismo nombre.
