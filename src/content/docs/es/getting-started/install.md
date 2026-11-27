---
title: "Instalar IbexWall"
description: "Instala los paquetes de IbexWall en Fedora, Ubuntu, Debian o Arch Linux."
sidebar:
  order: 1
---

:::note
Estos pasos describen los paquetes de la versión 1.0. La versión 1.0 aún no se ha publicado, así que hoy no hay nada que descargar. Los paquetes se adjuntarán a cada versión en la [página de versiones de GitHub](https://github.com/nubian-ibex/ibexwall/releases). Todavía no hay un repositorio de paquetes (COPR, PPA, OBS o AUR); están previstos.
:::

## Distribuciones compatibles

IbexWall se prueba en máquinas virtuales con Fedora, Ubuntu 24.04, Ubuntu 26.04, Debian y Arch Linux. Las distribuciones basadas en ellas, como EndeavourOS u Omarchy en la familia de Arch, deberían funcionar, pero se comprueban a mano y no en la matriz de pruebas.

IbexWall necesita systemd, polkit y nftables. Los paquetes dependen de ellos, así que tu gestor de paquetes los instala si faltan.

## Los paquetes

IbexWall se distribuye en tres paquetes en todas las familias, y un cuarto opcional.

- `ibexwall`: el demonio (`ibexwalld`), la línea de órdenes (`ibexctl`), el resolvedor de DNS seguro, los plugins, las unidades de systemd, la política de polkit y los usuarios que necesita.
- `ibexwall-desktop`: la ventana, el icono de la bandeja y el agente de sesión que muestra notificaciones. Depende de `ibexwall` en la misma versión, y de GTK 3 y WebKitGTK 4.1.
- `ibexwall-mcp`: el servidor que permite a un asistente de IA leer tu estado. Solo lo necesitas si piensas usar [Conectar una IA](/es/guides/connect-an-ai/).
- `ibexwall-apparmor` en Debian y Ubuntu, o `ibexwall-selinux` en Fedora: políticas que confinan el resolvedor, el servidor MCP y los plugins. Arch no incluye ninguna.

Recomendados pero no obligatorios: `chrony` (para el plugin de hora segura) y `firewalld` o `ufw` (para que la pantalla del cortafuegos controle el cortafuegos que ya usas).

## Fedora

Descarga los paquetes de la versión y luego instálalos desde la carpeta donde los guardaste.

```sh
sudo dnf install ./ibexwall-*.rpm
```

Esto instala todo lo que hay en la carpeta, incluido `ibexwall-selinux`. Si solo quieres algunos, indica los nombres de los archivos en lugar de usar el comodín.

## Ubuntu y Debian

```sh
sudo apt install ./ibexwall_*.deb ./ibexwall-desktop_*.deb ./ibexwall-apparmor_*.deb
```

Añade `./ibexwall-mcp_*.deb` si quieres el servidor para asistentes. Al dar a `apt` las rutas de los archivos, puede obtener las dependencias desde tus repositorios habituales.

## Arch Linux

```sh
sudo pacman -U ibexwall-*.pkg.tar.zst
```

Como en Fedora, indica los nombres de los archivos si no quieres todos.

## Qué activa la instalación

La instalación solo crea usuarios y directorios, y activa sockets: el socket de control (`/run/ibexwall/core.sock`) y un socket por plugin. Un socket no cuesta nada hasta que algo se conecta a él, y entonces systemd inicia el programa que hay detrás.

La instalación no aplica ningún cambio de IbexWall. Tu cortafuegos, DNS, ajustes del kernel y unidades siguen como estaban. Todo cambio sigue necesitando un plan y tu aprobación. El resolvedor de DNS seguro, el monitor de conexiones, el servidor MCP y el agente de sesión permanecen apagados hasta que se usan.

## Abrir la aplicación

Abre **IbexWall** desde el menú de aplicaciones, o ejecuta:

```sh
ibexwall-desktop
```

Sin el paquete de escritorio puedes usar la línea de órdenes. `ibexctl status` muestra que el demonio responde, e `ibexctl tui` abre una interfaz en la terminal. Consulta [la línea de órdenes](/es/guides/command-line/).

## Verificar una descarga

Las versiones incluyen sumas de comprobación, firmas, una lista de materiales de software y una declaración de procedencia. Compruébalas antes de instalar. Los pasos están en [Verificación de versiones](/reference/release-verification/).

## Actualizar

Instala los paquetes más nuevos igual que instalaste los primeros. La actualización reinicia el demonio y los servicios de los plugins con los nuevos archivos. Los cambios que hiciste, tu Historial y tus reglas de cortafuegos se conservan.

Para quitar IbexWall, consulta [Desinstalar](/es/guides/uninstall/).
