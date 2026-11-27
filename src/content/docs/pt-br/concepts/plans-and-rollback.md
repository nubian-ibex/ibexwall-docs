---
title: "Planos e reversão"
description: "Como o IbexWall planeja, aplica, confirma e desfaz cada mudança."
sidebar:
  order: 1
---

Toda mudança que o IbexWall faz passa pelas mesmas etapas. É isso que permite experimentar uma configuração sem a preocupação de ficar preso a ela.

## Pontos de restauração

Um ponto de restauração é um nome que você dá ao estado atual: tudo o que o IbexWall mudar depois dele pode ser desfeito de uma só vez, da mudança mais recente para a mais antiga. Crie um antes de experimentar algo grande, com `ibexctl restore-point create NAME`, e volte com `ibexctl restore-point go NAME` (o aplicativo tem o mesmo cartão no Histórico). Ao voltar, são mostradas as mudanças que serão desfeitas antes de desfazê-las, e uma falha no meio do caminho interrompe o processo e informa a mudança, deixando o restante para uma nova tentativa.

## As etapas

1. **Plano.** Um plugin descreve uma mudança e o núcleo a transforma em um plano: os arquivos, unidades do systemd, parâmetros do kernel ou regras de firewall exatos, uma prévia da diferença e o que pode quebrar. Um plano não altera nada. Na linha de comando é o `ibexctl plan`, e o aplicativo o mostra como a primeira etapa, Revisar, do painel de revisão.
2. **Snapshot.** Antes de aplicar, o núcleo salva o que a mudança está prestes a tocar. As telas chamam isso de ponto de restauração.
3. **Aprovação.** Você aprova o plano. Aplicar exige direitos de administrador, então o desktop pede a sua senha.
4. **Aplicação.** Apenas o núcleo, o daemon que roda como root, aplica a mudança. Os plugins nunca fazem isso.
5. **Confirmação.** Algumas mudanças podem cortar a sua rede, como uma regra de firewall, o DNS seguro ou o modo emergência. Nesses casos, o IbexWall espera a sua confirmação. A janela padrão é de 60 segundos, e a tela mostra os segundos restantes. Se você não confirmar, a mudança é desfeita sozinha.

Na linha de comando, uma mudança que aguarda confirmação sai com o código 5 e mostra o comando para mantê-la:

```sh
ibexctl confirm TRANSACTION_ID
```

Você pode escolher outra janela com `ibexctl apply PLAN_ID --confirm-timeout SECONDS`.

## Histórico

O **Histórico** lista todas as mudanças, quem as aprovou e o resultado:

- Aplicada e mantida.
- Desfeita.
- Aguardando confirmação.
- Falhou (desfeita).

Cada entrada tem um botão **Desfazer esta alteração**. Na linha de comando, `ibexctl history` lista as transações e `ibexctl rollback TRANSACTION_ID` desfaz uma delas.

## O que uma reversão restaura

Uma reversão devolve o que o snapshot continha, que é o que aquela mudança tocou: arquivos e drop-ins, unidades, parâmetros do kernel, bloqueios de módulos, políticas de navegador e regras de firewall do IbexWall. Reverter várias mudanças vai da mais recente para a mais antiga.

O snapshot contém apenas o que o IbexWall mudou, então uma reversão não pode ser apontada para um arquivo ou uma tabela que pertença à sua distribuição ou a outro programa.

O IbexWall também se recupera sozinho. Se o daemon for encerrado no meio de uma aplicação, a próxima inicialização reverte a transação. Se uma mudança falhar no meio do caminho, ela é desfeita.

## O que ele não consegue restaurar

Nem tudo pode ser desfeito, e o IbexWall avisa antes de você aplicar.

- Algumas mudanças só podem ser desfeitas depois de uma reinicialização. Proibir o carregamento de outro kernel é uma delas: o plano avisa "Isto não pode ser desfeito até o computador reiniciar."
- Mudanças que não podem ser desfeitas de forma alguma trazem um aviso e exigem um consentimento extra. Elas ficam fora da promessa de que tudo é reversível, e o assistente de IA nunca pode propô-las.
- Coisas que você faz fora do IbexWall, como instalar um pacote por conta própria, não estão em nenhum snapshot.

## A cadeia de auditoria

O IbexWall mantém um registro de auditoria das mudanças em que cada entrada inclui um hash da anterior. Se uma linha for removida ou editada, a cadeia se rompe. Confira com:

```sh
ibexctl audit verify
```

Ele mostra `audit chain valid (N entries)` ou informa onde a cadeia está rompida. Cada entrada indica quem agiu (o seu usuário, o cliente de um assistente ou o próprio IbexWall), o resumo criptográfico do plano e o resultado.

:::caution
A cadeia detecta adulteração; ela não a impede. Alguém com root na sua máquina ainda pode truncar o registro. Veja [Modelo de segurança](/pt-br/concepts/security-model/).
:::
