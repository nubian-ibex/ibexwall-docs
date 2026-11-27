---
title: "Documentación de IbexWall"
description: "Cómo instalar, usar y entender IbexWall, un centro de seguridad gratuito para escritorios Linux."
sidebar:
  order: 1
---

IbexWall es un centro de seguridad libre y de código abierto (GPL-3.0-or-later) para escritorios Linux. Muestra lo seguro que está tu equipo con una puntuación sobre 100 y una lista de comprobaciones, explica en palabras sencillas qué arreglar y lo arregla con cambios que primero revisas y puedes deshacer.

Nada se cambia sin un plan que puedas leer. Cada cambio toma una instantánea antes de aplicarse, y puedes deshacerlo desde el Historial. IbexWall no tiene telemetría, ni cuentas, ni analíticas.

:::note
La versión 1.0 se está preparando y todavía no hay ninguna versión pública. Estas páginas describen cómo se pretende que funcione la versión 1.0. Los paquetes se publicarán con cada versión en la [página de versiones de GitHub](https://github.com/nubian-ibex/ibexwall/releases).
:::

## Para quién son estas páginas

Las guías están escritas para quienes usan un escritorio Linux y quieren protegerlo, conozcan o no la línea de órdenes. Las páginas de conceptos explican cómo hace cambios IbexWall y por qué está construido así, para quienes quieren saber qué se ejecuta como root en su máquina. Las páginas de contribución son para quienes quieren traducir o mejorar IbexWall.

IbexWall funciona en Fedora, Ubuntu 24.04 y 26.04, Debian y Arch Linux. Cada uno se ha probado en máquinas virtuales.

## Por dónde seguir

### Primeros pasos

- [Instalar IbexWall](/es/getting-started/install/): los paquetes, cómo instalarlos en cada distribución y cómo actualizar.
- [Primer arranque](/es/getting-started/first-run/): la puntuación, la pantalla Resumen y tu primer cambio.

### Conceptos

- [Planes y reversión](/es/concepts/plans-and-rollback/): cómo se planifica, aplica, confirma y deshace un cambio.
- [Plugins](/es/concepts/plugins/): qué es cada protección y qué puede hacer.
- [Privacidad](/es/concepts/privacy/): qué guarda IbexWall, dónde, y cómo comprobarlo.
- [Modelo de seguridad](/es/concepts/security-model/): quién puede hacer qué, y de qué no protege IbexWall.

### Guías

- [Refuerzo](/es/guides/hardening/): 26 ajustes del kernel, la red, el sistema de archivos y los módulos.
- [Cortafuegos y aplicaciones](/es/guides/firewall-and-apps/): quién puede llegar a este equipo y qué programas pueden acceder a la red.
- [DNS seguro](/es/guides/secure-dns/): consultas cifradas, bloqueo y DNS dividido.
- [Conectar una IA](/es/guides/connect-an-ai/): deja que un asistente lea tu estado y sugiera cambios.
- [La línea de órdenes](/es/guides/command-line/): `ibexctl` por tareas.
- [Solución de problemas](/es/guides/troubleshooting/): cuando algo no funciona.
- [Desinstalar](/es/guides/uninstall/): qué se deshace y qué se queda.

### Más

- [Preguntas frecuentes](/es/faq/)
- [Contribuir](/es/contributing/): compilar, probar y enviar cambios.
- [Traducir](/es/contributing/translating/): añadir o mejorar un idioma.

El código está en [github.com/nubian-ibex/ibexwall](https://github.com/nubian-ibex/ibexwall) y el sitio del proyecto es [ibexwall.com](https://ibexwall.com).
