---
title: "Plugins"
description: "O que é um plugin, o que cobrem os 32 oficiais e o que um plugin pode fazer."
sidebar:
  order: 2
---

Cada proteção no IbexWall é um plugin. Um plugin lê parte do seu sistema, relata achados e, quando consegue corrigir algo, descreve a mudança. Ele nunca aplica a mudança por conta própria: quem aplica é o núcleo, pelo mesmo processo de [plano, snapshot, aprovação e reversão](/pt-br/concepts/plans-and-rollback/) de todo o resto.

## Tipos

- **Verificação** (mostrado como "Somente leitura"): lê o sistema e relata. Não pode alterar nada.
- **Controle** (mostrado como "Altera o sistema"): também propõe mudanças, como uma regra de firewall ou um parâmetro do kernel. Um plugin de controle é sempre também uma verificação.

Cada plugin também tem uma origem, mostrada no cartão dele: Oficial, Comunidade ou Local.

## Os 32 plugins oficiais

A lista completa, com o que cada um lê e altera, está no [catálogo de plugins](/pt-br/reference/plugins/). Por área:

- **Rede:** DNS seguro (`net.dns`), Firewall (`net.firewall`), Portas abertas, vistas com o nmap (`net.exposure`), Hora segura (NTS) (`net.nts`), VPN e kill switch (`net.vpn`), Privacidade do Wi-Fi (`net.wifi`).
- **Apps:** Acesso à rede dos apps Flatpak (`apps.flatpak-network`), Permissões dos Flatpak (`apps.flatpak-perms`).
- **Endurecimento do sistema:** Endurecimento (`system.hardening`), Endurecimento do kernel (`system.sysctl`), Módulos do kernel (`system.modules`), Montagens temporárias (`system.mounts`), Core dumps (`system.coredump`).
- **Estado do sistema:** Segurança do sistema (`system.posture`), Portas expostas (`system.ports`), Contas (`system.accounts`), Servidor SSH (`system.ssh`), Bloqueio de tela (`system.session-lock`), Firmware (`system.firmware`), Atualizações automáticas (`system.updates`).
- **Auditorias e assistentes:** Auditoria de segurança com Lynis (`system.audit`), Verificação de perfil de segurança com OpenSCAP (`system.openscap`), Assistentes de IA (`system.assistant`).
- **Endpoint:** Antimalware (`endpoint.av`), Integridade de arquivos (`endpoint.integrity`), Modo emergência (`endpoint.isolate`), Persistência (`endpoint.persistence`), Busca por rootkits (`endpoint.rootkit`).
- **Dispositivos e privacidade:** Proteção de USB (`device.usb`), Câmera e microfone (`privacy.camera-mic`), Telemetria (`privacy.telemetry`).
- **Vulnerabilidades:** Vulnerabilidades conhecidas (`vuln.cves`).

Alguns plugins usam ferramentas externas que você mesmo instala: ClamAV e YARA, rkhunter e chkrootkit, nmap, Lynis, OpenSCAP, USBGuard, chrony. O IbexWall não as inclui.

## Ligar ou desligar um plugin

Abra **Plugins**. Cada plugin mostra Ligado ou Desligado, e um painel de detalhes lista os achados abertos e o que ele pode fazer. Alguns plugins começam ligados, como Segurança do sistema, Endurecimento e Endurecimento do kernel. Outros começam desligados, como DNS seguro, Firewall e Antimalware, porque mudam coisas ou executam varreduras.

Na linha de comando:

```sh
ibexctl plugins list
ibexctl plugins info net.dns
ibexctl plugins enable net.dns
ibexctl plugins disable net.dns
```

Ligar e desligar pede a senha de um administrador. Um plugin que o sistema não pode usar mostra "Incompatível com este sistema", e um plugin controlado por uma política da organização mostra "Definido pela sua organização".

## O que significam as permissões

Cada plugin declara o que pode fazer em um manifesto. O painel de detalhes mostra isso em frases simples:

- **Ler o sistema; ele não pode alterar nada:** o plugin não tem direito de escrita.
- **Alterar arquivos em ...:** as pastas em que ele pode escrever, como `/etc/ibexwall/dns`.
- **Controlar serviços:** as unidades do systemd que ele pode iniciar, parar ou reiniciar.
- **Definir parâmetros do kernel:** as chaves sysctl que ele pode definir.
- **Executar programas:** os comandos fixos que ele pode executar, sem shell.
- **Adicionar regras de firewall com prefixo próprio:** regras na tabela do IbexWall cujos nomes começam com o prefixo do plugin.

O núcleo confere cada mudança proposta com essa declaração ao planejar e novamente ao aplicar. Uma operação fora dela é recusada.

## Sandbox e assinaturas

Os plugins oficiais são um único programa assinado, iniciado pelo systemd uma vez por plugin. Cada um roda em sua própria unidade isolada: um usuário dinâmico, um sistema somente leitura, apenas as capabilities que o manifesto lista e nenhuma rede, a menos que declarada. Sob AppArmor ou SELinux, os plugins são ainda mais confinados.

Cada manifesto é assinado. O daemon é compilado com a chave pública do lançamento e recusa um manifesto que não confere, então um pacote instalado executa exatamente os plugins que trouxe. Um plugin local que você mesmo adiciona só é confiável por meio de um passo explícito e recebe o rótulo Local.
