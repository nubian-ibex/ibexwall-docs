---
title: "Documentação do IbexWall"
description: "Como instalar, usar e entender o IbexWall, um centro de segurança gratuito para desktops Linux."
sidebar:
  order: 1
---

O IbexWall é um centro de segurança livre e de código aberto (GPL-3.0-or-later) para desktops Linux. Ele mostra o quanto o seu computador está seguro com uma pontuação de 0 a 100 e uma lista de verificações, explica em palavras simples o que corrigir e corrige com mudanças que você revisa antes e pode desfazer.

Nada é alterado sem um plano que você possa ler. Toda mudança cria um snapshot antes de ser aplicada, e você pode desfazê-la pelo Histórico. O IbexWall não tem telemetria, contas nem análise de uso.

:::note
A versão 1.0 está sendo preparada e ainda não há lançamento público. Estas páginas descrevem como a versão 1.0 deve funcionar. Os pacotes serão publicados a cada lançamento na [página de lançamentos do GitHub](https://github.com/nubian-ibex/ibexwall/releases).
:::

## Para quem são estas páginas

Os guias são escritos para quem usa um desktop Linux e quer protegê-lo, conhecendo ou não a linha de comando. As páginas de conceitos explicam como o IbexWall faz mudanças e por que foi construído assim, para quem quer saber o que roda como root na própria máquina. As páginas de contribuição são para quem quer traduzir ou melhorar o IbexWall.

O IbexWall roda no Fedora, Ubuntu 24.04 e 26.04, Debian e Arch Linux. Cada um deles foi testado em máquinas virtuais.

## Para onde ir

### Primeiros passos

- [Instalar o IbexWall](/pt-br/getting-started/install/): os pacotes, a instalação em cada distribuição e a atualização.
- [Primeira execução](/pt-br/getting-started/first-run/): a pontuação, a tela Visão geral e a sua primeira mudança.

### Conceitos

- [Planos e reversão](/pt-br/concepts/plans-and-rollback/): como uma mudança é planejada, aplicada, confirmada e desfeita.
- [Plugins](/pt-br/concepts/plugins/): o que é cada proteção e o que ela pode fazer.
- [Privacidade](/pt-br/concepts/privacy/): o que o IbexWall guarda, onde, e como conferir.
- [Modelo de segurança](/pt-br/concepts/security-model/): quem pode fazer o quê e contra o que o IbexWall não protege.

### Guias

- [Hardening](/pt-br/guides/hardening/): 26 configurações de kernel, rede, sistema de arquivos e módulos.
- [Firewall e apps](/pt-br/guides/firewall-and-apps/): quem pode chegar a este computador e quais programas podem acessar a rede.
- [DNS seguro](/pt-br/guides/secure-dns/): consultas criptografadas, bloqueio e DNS dividido.
- [Conectar uma IA](/pt-br/guides/connect-an-ai/): deixe um assistente ler o seu status e sugerir mudanças.
- [A linha de comando](/pt-br/guides/command-line/): `ibexctl` por tarefa.
- [Solução de problemas](/pt-br/guides/troubleshooting/): quando algo não funciona.
- [Desinstalar](/pt-br/guides/uninstall/): o que é desfeito e o que fica.

### Mais

- [Perguntas frequentes](/pt-br/faq/)
- [Contribuir](/pt-br/contributing/): compilar, testar e enviar mudanças.
- [Traduzir](/pt-br/contributing/translating/): adicionar ou melhorar um idioma.

O código-fonte está em [github.com/nubian-ibex/ibexwall](https://github.com/nubian-ibex/ibexwall) e o site do projeto é [ibexwall.com](https://ibexwall.com).
