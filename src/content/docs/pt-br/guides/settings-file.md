---
title: "O arquivo de configurações"
description: "Salve as configurações do próprio IbexWall em um arquivo, guarde-o em um backup e traga-as de volta."
sidebar:
  order: 8
---

O IbexWall pode salvar as próprias configurações em um único arquivo JSON legível, para um backup, uma reinstalação ou um segundo computador. Importar um arquivo nunca altera o computador: grava as configurações do IbexWall, e depois você revisa e aplica em cada tela, como em qualquer mudança.

## O que há no arquivo

- As configurações que você escolheu e as do perfil ativo.
- Quais plugins estão ligados.
- Os nomes dos seus pontos de restauração. Eles estão ali para você ler: os snapshots por trás deles ficam no computador que os criou, e uma importação não cria pontos de restauração.
- Um resumo criptográfico (digest), para que um arquivo truncado ou editado seja recusado.

O arquivo não contém chaves de acesso, material criptográfico, histórico nem snapshots. A política de uma organização e seus travamentos nunca fazem parte dele.

## No aplicativo

Abra **Configurações** e procure **Arquivo de configurações** (a partir da 0.5.1).

- **Salvar em um arquivo** grava `ibexwall-state-DATE.json` na sua pasta pessoal, legível apenas por você, e mostra o caminho. Ele nunca sobrescreve um arquivo anterior.
- **Escolher um arquivo para importar** mostra o que o arquivo mudaria. Nada é gravado até você escolher **Importar**. O seu desktop pode pedir a senha de um administrador.

## Na linha de comando

Disponível a partir da 0.5.0; antes da 0.5.1, a lista mostrada antes da importação deixava algumas diferenças de fora:

```sh
ibexctl export ibexwall-state.json
ibexctl import ibexwall-state.json --dry-run
ibexctl import ibexwall-state.json
```

O `import` sempre mostra primeiro o que é diferente e depois pergunta antes de gravar. `--yes` pula a pergunta.

## O que uma importação grava

A importação substitui as suas configurações e as configurações de perfil pelas do arquivo, então uma configuração que o arquivo não tem desaparece. A lista mostrada antes de importar a inclui.

Uma configuração travada pela sua organização mantém o valor que este computador tem, e a lista a nomeia. Um arquivo que traz uma política de organização é recusado, assim como um que nomeia um plugin que esta versão do IbexWall não tem.
