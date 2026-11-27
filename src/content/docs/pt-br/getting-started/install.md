---
title: "Instalar o IbexWall"
description: "Instale os pacotes do IbexWall no Fedora, Ubuntu, Debian ou Arch Linux."
sidebar:
  order: 1
---

:::note
Estes passos descrevem os pacotes da versão 1.0. A versão 1.0 ainda não foi lançada, então não há nada para baixar hoje. Os pacotes serão anexados a cada lançamento na [página de lançamentos do GitHub](https://github.com/nubian-ibex/ibexwall/releases). Ainda não há repositório de pacotes (COPR, PPA, OBS ou AUR); eles estão planejados.
:::

## Distribuições suportadas

O IbexWall é testado em máquinas virtuais no Fedora, Ubuntu 24.04, Ubuntu 26.04, Debian e Arch Linux. Distribuições baseadas nelas, como EndeavourOS ou Omarchy, do lado do Arch, devem funcionar, mas são conferidas manualmente e não na matriz de testes.

O IbexWall precisa de systemd, polkit e nftables. Os pacotes dependem deles, então o seu gerenciador de pacotes os instala se estiverem faltando.

## Os pacotes

O IbexWall vem em três pacotes em todas as famílias, e um quarto opcional.

- `ibexwall`: o daemon (`ibexwalld`), a linha de comando (`ibexctl`), o resolvedor de DNS seguro, os plugins, as unidades do systemd, a política do polkit e os usuários de que ele precisa.
- `ibexwall-desktop`: a janela, o ícone da bandeja e o agente de sessão que mostra notificações. Depende do `ibexwall` na mesma versão, do GTK 3 e do WebKitGTK 4.1.
- `ibexwall-mcp`: o servidor que permite a um assistente de IA ler o seu status. Você só precisa dele se pretende usar [Conectar uma IA](/pt-br/guides/connect-an-ai/).
- `ibexwall-apparmor` no Debian e no Ubuntu, ou `ibexwall-selinux` no Fedora: políticas que confinam o resolvedor, o servidor MCP e os plugins. O Arch não distribui nenhuma das duas.

Recomendados, mas não obrigatórios: `chrony` (para o plugin de hora segura) e `firewalld` ou `ufw` (para que a tela de firewall controle o firewall que você já usa).

## Fedora

Baixe os pacotes do lançamento e instale-os a partir da pasta onde os salvou.

```sh
sudo dnf install ./ibexwall-*.rpm
```

Isso instala tudo o que está na pasta, inclusive o `ibexwall-selinux`. Se você quiser apenas alguns, informe os nomes dos arquivos em vez de usar o curinga.

## Ubuntu e Debian

```sh
sudo apt install ./ibexwall_*.deb ./ibexwall-desktop_*.deb ./ibexwall-apparmor_*.deb
```

Acrescente `./ibexwall-mcp_*.deb` se quiser o servidor para assistentes. Ao receber os caminhos dos arquivos, o `apt` pode buscar as dependências nos seus repositórios normais.

## Arch Linux

```sh
sudo pacman -U ibexwall-*.pkg.tar.zst
```

Como no Fedora, informe os nomes dos arquivos se não quiser todos.

## O que a instalação liga

A instalação apenas cria usuários e diretórios e liga sockets: o socket de controle (`/run/ibexwall/core.sock`) e um socket por plugin. Um socket não custa nada até algo se conectar a ele, e então o systemd inicia o programa por trás dele.

A instalação não aplica nenhuma mudança do IbexWall. Seu firewall, DNS, parâmetros do kernel e unidades continuam como estavam. Toda mudança ainda precisa de um plano e da sua aprovação. O resolvedor de DNS seguro, o monitor de conexões, o servidor MCP e o agente de sessão ficam desligados até serem usados.

## Abrir o aplicativo

Abra o **IbexWall** pelo menu de aplicativos ou execute:

```sh
ibexwall-desktop
```

Sem o pacote desktop, você pode usar a linha de comando. `ibexctl status` mostra que o daemon responde, e `ibexctl tui` abre uma interface no terminal. Veja [a linha de comando](/pt-br/guides/command-line/).

## Verificar um download

Os lançamentos trazem somas de verificação, assinaturas, uma lista de materiais de software e uma declaração de proveniência. Confira-os antes de instalar. Os passos estão em [Verificação de lançamentos](/reference/release-verification/).

## Atualizar

Instale os pacotes mais novos da mesma forma que instalou os primeiros. A atualização reinicia o daemon e os serviços dos plugins com os novos arquivos. As mudanças que você fez, o seu Histórico e as regras de firewall permanecem.

Para remover o IbexWall, veja [Desinstalar](/pt-br/guides/uninstall/).
