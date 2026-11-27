---
title: "Sistemas compatíveis"
description: "Em quais distribuições, desktops e sistemas derivados o IbexWall funciona, e o quão coberto cada um está."
sidebar:
  order: 3
---

## Coberto pela matriz de testes

Cada versão roda testes automatizados em máquinas virtuais para estas:

- Fedora 44 e 45
- Ubuntu 24.04 LTS e 26.04
- Debian 13
- Arch Linux

Desktops da matriz: GNOME, KDE Plasma e Hyprland, com Xfce como melhor esforço, em Wayland e X11.

## Conferido à mão (2026-11, v0.7.x)

Em desktops reais instalamos o IbexWall, rodamos o assistente de primeira execução, as verificações, o pedido de senha, o agente de sessão no login e um desfazer, e rodamos as varreduras que as ferramentas de cada máquina permitem (nmap, rkhunter, ClamAV e YARA):

- Fedora 45, KDE Plasma (Wayland)
- Ubuntu 26.10, KDE Plasma (Wayland)
- Debian 13, GNOME (Wayland)
- EndeavourOS (Arch), KDE Plasma (Wayland)

O app e a linha de comando também iniciaram varreduras em todos estes.

## Cobertura parcial

- openSUSE Leap 16.1: o pacote principal funciona (serviço, verificações e auditoria conferidos). O pacote do app ainda não é instalável, porque a dependência do WebKitGTK tem outro nome de pacote ali; o suporte está planejado.
- Varreduras com o SELinux em modo impositivo estão conferidas no Fedora, com o módulo `ibexwall-selinux` que o pacote leva.

## Sabe-se que não funciona

- **Sistemas sem systemd**, como Gentoo, Calculate Linux ou antiX: os binários rodam, mas o serviço, os plugins e o isolamento deles são serviços do systemd, e são eles que mantêm tudo reversível. Não há suporte a OpenRC planejado.
- **Kernels sem BTF**: o monitor de conexões por trás de "Apps e rede" roda em modo degradado.
- **Sistemas de servidor imutáveis**, como o Flatcar: sem sessão gráfica e sem gerenciador de pacotes para instalar os pacotes.

## Distribuições derivadas

Uma derivada de uma família coberta funciona quando traz systemd, polkit e nftables, como o EndeavourOS e o Omarchy (Arch). Os módulos de isolamento seguem a base: AppArmor nas derivadas de Debian e Ubuntu, SELinux nas derivadas de Fedora e RHEL. Numa derivada, instale os pacotes feitos para a base dela e relate o que se comportar diferente.
