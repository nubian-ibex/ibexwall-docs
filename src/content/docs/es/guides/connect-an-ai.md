---
title: "Conectar una IA"
description: "Deja que un asistente de IA lea tu estado de seguridad y sugiera cambios, sin que pueda aplicar ninguno."
sidebar:
  order: 4
---

IbexWall puede comunicarse con un asistente de IA mediante el Model Context Protocol (MCP). El asistente puede leer tu puntuación y tus hallazgos y, si lo permites, mostrarte lo que haría un cambio o dejar una sugerencia. No puede aplicar, aprobar ni deshacer nada. Solo tú puedes, con tu contraseña.

Para esto se necesita el paquete `ibexwall-mcp`.

## Conectar un programa

1. Abre **Conectar una IA**.
2. Elige en las tarjetas el programa que usas: Claude Code, OpenCode, VS Code, Cursor o Gemini CLI. Cada tarjeta indica si además puede llegar a un servidor en otra máquina; Gemini CLI no puede, porque su archivo de ajustes no tiene una forma documentada de mantener la clave fuera del archivo.
3. Copia el texto mostrado y ponlo en el archivo que la pantalla indica para ese programa.
4. Elige qué puede hacer.

Sin una elección, una IA solo puede leer tu puntuación y tus hallazgos. Los tres niveles son:

- **Solo lectura:** tu puntuación, tus hallazgos y los eventos recientes, y nada más.
- **Leer y planificar:** además muestra lo que haría un cambio, sin realizarlo.
- **Leer, planificar y sugerir cambios:** además deja una sugerencia para que la apruebes o la rechaces.

El usuario que ejecuta el programa debe estar en el grupo `ibexwall-assistants` y volver a iniciar sesión:

```sh
sudo usermod -aG ibexwall-assistants $USER
```

En la línea de órdenes, `ibexctl mcp config claude-code` imprime el fragmento y la sección correspondiente de `/etc/ibexwall/mcp.toml`. Los demás nombres son `opencode`, `vscode`, `cursor` y `gemini-cli`. Cursor lee `~/.cursor/mcp.json` (o `.cursor/mcp.json` en un proyecto) y Gemini CLI lee `~/.gemini/settings.json`. Añade `--with-proposals` para incluir sugerencias. Imprimirlo no necesita el demonio y no cambia nada.

## Qué ve un asistente

Los nombres, direcciones, nombres de redes Wi-Fi y carpetas personales se sustituyen por seudónimos estables antes de que el asistente los vea. El texto que viene de fuera, como un dominio o el nombre de un programa, se marca como no comprobado, para que no pueda hacerse pasar por una instrucción. Los plugins sensibles están cerrados de forma predeterminada, y las respuestas tienen límites de tamaño y de frecuencia.

Todo lo que permiten los alcances sigue yendo al modelo que conectaste. Para cualquier cosa más allá de la postura, prefiere un modelo local.

Cada llamada que hace un asistente se escribe en `~/.local/state/ibexwall/mcp-audit.jsonl` antes de ejecutarse. Comprueba que no se haya eliminado ninguna línea con:

```sh
ibexwall-mcp --verify-log
```

## Revisar sus sugerencias

Las sugerencias aparecen en la pantalla **Asistente de IA**, marcadas como "Sugerido por CLIENT (una IA)", con las operaciones exactas que cambiarían. La explicación del propio asistente se muestra como texto "Escrito por la IA, no comprobado por IbexWall", así que lee el plan y no las palabras.

Pulsa **Aprobar y aplicar** o **Rechazar**. Si el plan cambió desde que se sugirió, no se aplica nada y se te pide que se vuelva a sugerir. Las sugerencias caducan al cabo de un día, y nunca se aceptan cambios que no se puedan deshacer. Pueden esperar como máximo 20, y 8 por cliente.

```sh
ibexctl proposals list
ibexctl proposals show ID
ibexctl proposals approve ID
ibexctl proposals reject ID
```

## Acceso remoto por HTTPS

Desactivado de forma predeterminada. Cuando está activado, un asistente en otro equipo puede conectarse, pero solo mediante TLS y solo con una clave que tú creas. No hay modo sin cifrado.

1. En **Conectar una IA**, crea un certificado para los nombres o direcciones que usará el otro equipo. Es válido durante un año. La pantalla muestra su huella SHA-256: compruébala en el otro equipo antes de confiar en el certificado.
2. Crea una clave: dale un nombre, indica qué puede hacer y, opcionalmente, una fecha de fin. Cópiala ahora. Se muestra una sola vez, e IbexWall solo guarda un hash.
3. Elige dónde escuchar (`127.0.0.1` lo mantiene en este equipo; `0.0.0.0` con un puerto deja entrar a otros equipos) y actívalo.
4. En el otro equipo, guarda la clave en la variable de entorno `IBEXWALL_MCP_TOKEN`.

Desde la línea de órdenes, `ibexctl mcp token --name "work laptop" --preset propose --expires 2027-01-31` crea una clave y planifica el cambio que le permite entrar, e `ibexctl mcp config claude-code --url https://HOST:PORT/mcp` imprime el fragmento remoto.

Para quitar una clave, pulsa **Quitar** junto a ella y aplica el cambio. Deja de funcionar al instante. Una clave robada funciona hasta que se quita o caduca, así que pon fecha de fin a las claves.
