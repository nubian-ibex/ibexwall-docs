---
title: "Solução de problemas"
description: "O que conferir quando o IbexWall não responde, um plugin falha, uma mudança é desfeita ou a rede para."
sidebar:
  order: 7
---

## O daemon não responde

A janela diz "Não foi possível falar com o serviço do IbexWall", ou o `ibexctl` mostra `cannot reach ibexwalld at /run/ibexwall/core.sock`. Suas proteções continuam funcionando: a janela só não consegue ler o estado delas.

```sh
systemctl status ibexwalld.socket ibexwalld.service
journalctl -u ibexwalld -b
```

O socket deve estar ativo. O daemon é iniciado pelo socket na primeira vez que algo se conecta, então `ibexctl status` o inicia. Se o socket não estiver ativo, inicie-o com `sudo systemctl start ibexwalld.socket`. Se o daemon não conseguir iniciar, o journal explica o motivo.

Se a mensagem for "Permissão necessária", a sua conta não tem permissão para ler essa informação. Peça a um administrador que libere a ação do polkit citada na mensagem.

## Nenhum nome é resolvido depois que a configuração de DNS mudou

Se o computador deixou de usar a configuração de DNS para a qual o DNS seguro foi aplicado (systemd-resolved removido ou desativado, `/etc/resolv.conf` substituído), o bloqueio ao DNS sem criptografia permanece e pode ser que nada responda. Desfaça as mudanças do DNS seguro, da mais recente para a mais antiga, no **Histórico** ou na linha de comando:

```sh
ibexctl history
sudo ibexctl rollback TRANSACTION_ID
```

A partir da 0.7.0, a tela DNS seguro informa esse estado, inclusive logo após uma reinicialização. Em versões anteriores, ela pode mostrar o último resultado de antes da mudança até você pressionar **Verificar agora**. Desfazer pode ligar o systemd-resolved novamente, porque esse era o estado dele quando a mudança foi aplicada.

## A janela abre em branco

Em algumas configurações gráficas, a visualização web que desenha a janela não mostra nada. Em máquinas virtuais VMware e VirtualBox com sessão X11, o IbexWall resolve isso sozinho, a partir da 0.6.0. Em outros ambientes, ou em uma versão anterior, inicie-o com o renderizador do WebKitGTK que causa o problema desligado:

```sh
WEBKIT_DISABLE_DMABUF_RENDERER=1 ibexwall-desktop
```

Se isso ajudar, informe qual é o seu adaptador gráfico. A [página do Tauri sobre problemas gráficos no Linux](https://v2.tauri.app/develop/debug/linux-graphics/) lista outras alternativas.

## Uma mudança pede senha, ou falha sem pedir

Ligar um plugin, mudar o firewall ou o DNS e desfazer uma mudança exigem um administrador do computador. O aplicativo mostra "Aguardando autorização" e o seu desktop mostra a janela de senha; digite a sua senha ali. Se a janela estiver atrás de outra, procure-a na barra de tarefas.

- "A mudança não foi autorizada": a senha estava errada, a janela foi fechada ou a sua conta não é de administrador. Peça a um administrador, ou peça que um deles digite a senha dele.
- "nenhuma janela de senha pôde ser exibida": nenhum agente de autenticação está em execução na sua sessão. É o caso por SSH, em um console de texto e com alguns gerenciadores de janelas mínimos. Execute a mudança com `sudo ibexctl`, ou inicie um agente do polkit junto com o seu gerenciador de janelas.
- O `ibexctl` mostra `AuthenticationRequired`: foi executado sem terminal ou com `--no-ask-password`. Execute-o em um terminal, ou com `sudo`.

## Um plugin mostra um erro

Um plugin que para de responder é reiniciado e marcado como degradado. `ibexctl status` lista o que está degradado. Cada plugin roda em sua própria unidade:

```sh
systemctl status ibexwall-plugin-dns.service
journalctl -u ibexwall-plugin-dns -b
```

Substitua `dns` pelo nome curto do plugin (`net.dns` é `ibexwall-plugin-dns`). Um plugin "Incompatível com este sistema" não se aplica à sua distribuição. Se um plugin for recusado porque a assinatura do manifesto não confere, os arquivos do pacote foram alterados; reinstale o pacote e [verifique o download](/reference/release-verification/).

Plugins que dependem de ferramentas externas (ClamAV, nmap, Lynis e outras) informam que a ferramenta está faltando até que você a instale.

## Uma mudança foi desfeita

Abra o **Histórico**. "Desfeita" significa que você ou um tempo limite a reverteu. "Falhou (desfeita)" significa que a aplicação não terminou, então o IbexWall voltou tudo ao que era. Uma mudança que podia afetar a sua rede e não foi confirmada a tempo é desfeita sozinha; isso é proposital. Aplique de novo e pressione **Manter alterações** antes que a contagem regressiva termine.

## Você perdeu a rede

As mudanças que podem cortar a rede (regras de firewall, DNS seguro, modo emergência) se revertem sozinhas se você não as confirmar, por padrão depois de 60 segundos. Aguarde a contagem regressiva. Se não conseguir usar a janela, `ibexctl history` e `ibexctl rollback TRANSACTION_ID` funcionam em um terminal.

Se o próprio daemon morrer, o IbexWall falha aberto: a rede continua funcionando. Se o resolvedor do DNS seguro falhar três vezes em 60 segundos, um mecanismo de segurança restaura o resolvedor do sistema. Se você estiver na rede de um hotel ou aeroporto, veja os passos para portais cativos em [DNS seguro](/pt-br/guides/secure-dns/).

## Negação do SELinux ou do AppArmor

No Fedora, procure as negações com:

```sh
sudo ausearch -m avc -ts recent
```

No Ubuntu e no Debian:

```sh
sudo journalctl -k | grep -i apparmor
```

As políticas foram exercitadas sem nenhuma negação em toda a carga de trabalho, então uma negação merece um relato de bug. Inclua a linha. Para descartar a política como causa, você pode remover `ibexwall-selinux` ou `ibexwall-apparmor`; o restante do IbexWall continua funcionando.

## Onde ficam os logs

- `journalctl -u ibexwalld`: o daemon.
- `journalctl -u ibexwall-plugin-NAME`: um plugin.
- `journalctl -u ibexwall-dns`: o resolvedor do DNS seguro.
- `journalctl -u ibexwall-monitor`: o monitor de conexões.
- `journalctl -u ibexwall-mcp`: o servidor MCP.
- `journalctl --user -u ibexwall-agent`: o agente de sessão que mostra notificações.

Os logs do IbexWall não trazem segredos nem os nomes consultados no DNS.

## Relatar um problema

Abra uma issue em [github.com/nubian-ibex/ibexwall/issues](https://github.com/nubian-ibex/ibexwall/issues) com:

- a saída de `ibexctl status`,
- a sua distribuição e a versão,
- o que você fez, o que esperava e o que aconteceu,
- as linhas relevantes do journal.

Confira o que você cola antes de enviar. Remova chaves de acesso (`ibx_...`), perfis de VPN e chaves privadas, e qualquer coisa com o seu nome ou endereços que queira manter privados. O IbexWall esconde arquivos privados nas prévias, mas o histórico do seu terminal é responsabilidade sua.

Para relatar um problema de segurança, não abra uma issue pública. Use os [GitHub Security Advisories](https://github.com/nubian-ibex/ibexwall/security/advisories/new).
