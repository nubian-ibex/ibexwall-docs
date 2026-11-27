---
title: "Traducir"
description: "Añade un idioma a IbexWall o mejora uno existente; no hace falta cambiar código."
sidebar:
  order: 2
---

El inglés es el idioma de origen y el de reserva. IbexWall incluye inglés, portugués (Brasil), español, francés y alemán. Arranca en el idioma que pide tu sistema (a partir de `LANG`, o del primer idioma de la sesión que esté incluido), a menos que elijas uno en Ajustes.

Un idioma es un conjunto de archivos de texto y una línea en una lista. No necesitas escribir código para añadir uno, salvo dos pequeñas ramas de notificaciones que se describen más abajo.

## Añadir un idioma

Todas las rutas están en el [repositorio de la aplicación](https://github.com/nubian-ibex/ibexwall).

1. Elige la etiqueta de idioma, por ejemplo `it`, `ja` o `pt-PT`. Añádela a `LOCALES` en `crates/ibexwall-proto/src/names.rs`.
2. Copia `ui/locales/en/ui.ftl` a `ui/locales/TAG/ui.ftl` y tradúcelo.
3. Para cada plugin que tenga `plugins/ID/locales/en.ftl`, cópialo a `plugins/ID/locales/TAG.ftl` y tradúcelo.
4. En cada `plugins/ID/plugin.toml`, añade `TAG = "..."` bajo `[name]` y bajo `[description]`. Después ejecuta `cargo xtask devkey` para volver a firmar los manifiestos.
5. En `catalog/hardening.json`, añade `TAG` a `title`, `summary` y `breaks` de cada elemento.
6. Comprueba tu trabajo:

   ```sh
   node scripts/check-locales.mjs TAG
   cargo nextest run -p ibexwall-proto
   ```

   Ambos enumeran lo que falta.

La aplicación encuentra un idioma por el nombre de la carpeta bajo `ui/locales`, y el selector de idioma muestra cada idioma con su propio nombre.

El menú de la bandeja y las notificaciones del agente de sesión están en `ui/src-tauri/src/lib.rs` y `crates/ibexwall-agent/src/main.rs`. Añade una rama para tu idioma en cada uno.

Para mejorar un idioma existente, edita sus archivos en los mismos lugares y ejecuta las mismas comprobaciones.

## Reglas para el texto

Los archivos de texto usan el formato Fluent. Sigue estas reglas y el verificador no se quejará.

- Conserva todas las `{ $variable }`. Puedes moverlas dentro de la frase.
- Una elección, como `{ $n -> [one] ... *[other] ... }`, debe poner cada variante en su propia línea. Si no, Fluent descarta el mensaje entero sin avisar. El verificador lo señala.
- No traduzcas nombres de productos, órdenes, rutas de archivos, nombres de unidades ni nada entre comillas invertidas.
- No uses la raya larga ni la corta. Usa una coma, dos puntos o dos frases.
- Usa la misma palabra para la misma idea en todas partes (cortafuegos, instantánea, refuerzo). El glosario de cada idioma es la elección ya hecha en su `ui.ftl`; léelo antes de empezar.
- Mantén un tono tranquilo, sencillo y breve. Di qué ocurre y qué puede hacer la persona.

## Enviarlo

Envía tu trabajo como una pull request. Cada commit necesita una firma de conformidad (`git commit -s`); consulta [Contribuir](/es/contributing/). Si dudas sobre un término, abre igualmente la pull request y pregunta en ella.
