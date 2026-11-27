---
title: "A linha de comando"
description: "Use o ibexctl para verificar, planejar, aplicar e desfazer mudanças em um terminal."
sidebar:
  order: 5
---

`ibexctl` é a linha de comando do IbexWall. Ele faz o que a janela faz, por meio do mesmo daemon e das mesmas verificações do polkit, então uma mudança ainda precisa de um plano e da aprovação de um administrador. Vem com o pacote `ibexwall`.

Acrescente `--json` a qualquer comando para obter uma saída legível por máquina:

```sh
ibexctl --json status
```

## Status e verificações

```sh
ibexctl status
ibexctl check
ibexctl check system.posture
ibexctl findings
ibexctl findings --plugin net.dns
```

`status` mostra a versão do daemon, a distribuição, o kernel e se algo está degradado. `check` executa as verificações de todos os plugins ligados, ou de um só, e lista os achados. `findings` lista o que foi encontrado da última vez, sem executar nada.

## Plugins

```sh
ibexctl plugins list
ibexctl plugins info system.hardening
ibexctl plugins enable net.dns
ibexctl plugins disable net.dns
```

Veja [Plugins](/pt-br/concepts/plugins/) para conhecer os ids.

## Planejar, aplicar, confirmar, reverter

```sh
ibexctl plan net.firewall --set allow=8080/tcp
ibexctl apply PLAN_ID
ibexctl apply PLAN_ID --confirm-timeout 90
ibexctl confirm TRANSACTION_ID
ibexctl history
ibexctl rollback TRANSACTION_ID
```

`plan` monta uma prévia e mostra o id do plano; `--set KEY=VALUE` passa uma configuração ao plugin, e `--set-file KEY=PATH` lê uma configuração de um arquivo de texto (até 64 KiB). Quando uma mudança pode cortar a rede, `apply` termina com "applied; awaiting confirmation" e sai com o código 5: execute `ibexctl confirm` para mantê-la, ou espere que seja desfeita. Veja [Planos e reversão](/pt-br/concepts/plans-and-rollback/).

```sh
ibexctl audit verify
ibexctl events
ibexctl events --follow
```

`audit verify` confere a cadeia de auditoria. `events` mostra os eventos recentes, e `--follow` transmite os novos à medida que chegam.

## Firewall e apps

```sh
ibexctl firewall status
ibexctl firewall allow service:http --yes
ibexctl firewall deny 8080/tcp
ibexctl firewall profile travel
ibexctl apps list
ibexctl apps info APP_KEY
ibexctl apps default ask
ibexctl apps set APP_KEY block
ibexctl prompts list
ibexctl prompts answer ID allow --scope always
```

Os comandos de firewall mostram o plano, a menos que você acrescente `--yes`. Os perfis precisam do firewalld. Veja [Firewall e apps](/pt-br/guides/firewall-and-apps/).

## Assistentes

```sh
ibexctl mcp config claude-code --with-proposals
ibexctl mcp token --name "work laptop" --preset plan --expires 2027-01-31
ibexctl proposals list --status pending
ibexctl proposals show ID
ibexctl proposals approve ID
ibexctl proposals reject ID
```

`mcp config` aceita `claude-code`, `opencode` ou `vscode`. Veja [Conectar uma IA](/pt-br/guides/connect-an-ai/).

## Códigos de saída

- `0`: concluído.
- `1`: um erro. Se não for possível falar com o daemon, a mensagem informa o socket.
- `2`: uso incorreto.
- `3`: permissão negada.
- `4`: travado por uma política da organização.
- `5`: aplicado e aguardando a sua confirmação.
- `10`: o `check` encontrou algo.

O código 10 permite usar `ibexctl check` em um script que deve falhar quando uma verificação falha.

## A interface no terminal

```sh
ibexctl tui
```

Isso abre uma interface interativa no terminal. Ela fala com o mesmo daemon, então funciona por SSH ou sem um ambiente gráfico.
