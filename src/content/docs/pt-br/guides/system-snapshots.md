---
title: "Snapshots do sistema"
description: "Faça o snapper criar um snapshot do sistema em torno das mudanças que trazem risco."
sidebar:
  order: 9
---

:::note
Disponível a partir da 0.6.0.
:::

O IbexWall pode desfazer as próprias mudanças, mas isso exige uma máquina que ainda inicie. Se você usa o [snapper](http://snapper.io/), o IbexWall pode pedir a ele um snapshot do sistema antes de uma mudança com risco e outro depois dela. Isso fica desligado até você ligar.

## Do que você precisa

- snapper instalado, com uma configuração chamada `root` que cubra `/`. Normalmente ele exige um sistema de arquivos raiz em Btrfs ou LVM thin.
- O IbexWall não configura o snapper. Siga o guia da sua distribuição, por exemplo `snapper -c root create-config /` em um sistema Btrfs adequado.

## Como ligar

No aplicativo, abra **Configurações** e use **Snapshots do sistema**. Onde não é possível criar snapshots, a tela explica o motivo e o interruptor fica desligado. Na linha de comando:

```sh
ibexctl snapshots status
ibexctl snapshots on
```

## Quais mudanças

As mudanças marcadas com risco: as que tocam a rede, o login ou a inicialização e as que exigem uma reinicialização para serem desfeitas. A revisão informa que um snapshot é criado antes. As demais mudanças não criam snapshot. Quando uma revisão reúne várias mudanças, as que criam um snapshot são aplicadas primeiro, para que o snapshot venha antes de todas elas.

## O que acontece

1. O IbexWall salva o seu [arquivo de configurações](/pt-br/guides/settings-file/) em `/etc/ibexwall/state-export.json`, para que o snapshot carregue o que você havia escolhido.
2. O snapper cria o primeiro snapshot. **Se isso falhar, nada é alterado** e o motivo é mostrado.
3. A mudança é aplicada.
4. O snapper cria o segundo snapshot, vinculado ao primeiro. Se este falhar, a mudança permanece aplicada e você é avisado.

O **Histórico** mostra os números dos snapshots. Os dois usam a limpeza `number` do snapper, então os seus limites do snapper decidem por quanto tempo eles são mantidos, e `snapper list` os mostra com a transação do IbexWall nos dados do usuário.

Se o snapper parar de funcionar e você precisar aplicar uma mudança, desligue os snapshots do sistema.

## Restaurar

O IbexWall nunca restaura nem apaga um snapshot: use o snapper, seguindo a documentação dele e a da sua distribuição. Uma restauração afeta tudo o que está no snapshot, não apenas o que o IbexWall mudou. Para desfazer só as mudanças do IbexWall, use o **Histórico** ou um [ponto de restauração](/pt-br/concepts/plans-and-rollback/).

## Timeshift

O IbexWall não controla o Timeshift. Se você o usa, crie um snapshot manualmente antes de uma mudança sobre a qual tenha dúvidas.
