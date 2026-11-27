---
title: "El archivo de ajustes"
description: "Guarda los ajustes propios de IbexWall en un archivo, consérvalo en una copia de seguridad y recupéralos."
sidebar:
  order: 8
---

IbexWall puede guardar sus propios ajustes en un único archivo JSON legible, para una copia de seguridad, una reinstalación o un segundo equipo. Importar un archivo nunca cambia el equipo: escribe los ajustes de IbexWall, y luego tú revisas y aplicas en cada pantalla, como con cualquier cambio.

## Qué hay en el archivo

- Los ajustes que elegiste y los del perfil activo.
- Qué plugins están activados.
- Los nombres de tus puntos de restauración. Están ahí para que los leas: las instantáneas que hay detrás permanecen en el equipo que las creó, y una importación no crea puntos de restauración.
- Un resumen criptográfico (digest), para que un archivo truncado o editado se rechace.

El archivo no contiene claves de acceso, material criptográfico, historial ni instantáneas. La política de una organización y sus bloqueos nunca forman parte de él.

## En la aplicación

Abre **Ajustes** y busca **Archivo de ajustes** (desde la 0.5.1).

- **Guardar en un archivo** escribe `ibexwall-state-DATE.json` en tu carpeta personal, legible solo por ti, y muestra la ruta. Nunca sobrescribe un archivo anterior.
- **Elegir un archivo para importar** muestra lo que cambiaría el archivo. No se escribe nada hasta que elijas **Importar**. Tu escritorio puede pedir una contraseña de administrador.

## En la línea de órdenes

Disponible desde la 0.5.0; antes de la 0.5.1, la lista mostrada antes de importar omitía algunas diferencias:

```sh
ibexctl export ibexwall-state.json
ibexctl import ibexwall-state.json --dry-run
ibexctl import ibexwall-state.json
```

`import` siempre muestra primero lo que difiere y luego pregunta antes de escribir. `--yes` omite la pregunta.

## Qué escribe una importación

La importación sustituye tus ajustes y los ajustes de perfil por los del archivo, así que un ajuste que el archivo no tiene desaparece. La lista mostrada antes de importar lo incluye.

Un ajuste que tu organización bloquea conserva el valor que tiene este equipo, y la lista lo nombra. Un archivo que lleva una política de organización se rechaza, igual que uno que nombra un plugin que esta versión de IbexWall no tiene.
