---
title: "Traduzir"
description: "Adicione um idioma ao IbexWall ou melhore um existente; não é preciso mudar código."
sidebar:
  order: 2
---

O inglês é o idioma de origem e o de reserva. O IbexWall vem com inglês, português (Brasil), espanhol, francês e alemão. Ele inicia no idioma que o seu sistema pede (a partir de `LANG`, ou do primeiro idioma da sessão que esteja incluído), a menos que você escolha um em Configurações.

Um idioma é um conjunto de arquivos de texto e uma linha em uma lista. Você não precisa escrever código para adicionar um, exceto por dois pequenos ramos de notificação descritos abaixo.

## Adicionar um idioma

Todos os caminhos são do [repositório do aplicativo](https://github.com/nubian-ibex/ibexwall).

1. Escolha a etiqueta do idioma, por exemplo `it`, `ja` ou `pt-PT`. Adicione-a a `LOCALES` em `crates/ibexwall-proto/src/names.rs`.
2. Copie `ui/locales/en/ui.ftl` para `ui/locales/TAG/ui.ftl` e traduza-o.
3. Para cada plugin que tem `plugins/ID/locales/en.ftl`, copie-o para `plugins/ID/locales/TAG.ftl` e traduza-o.
4. Em cada `plugins/ID/plugin.toml`, adicione `TAG = "..."` em `[name]` e em `[description]`. Depois execute `cargo xtask devkey` para assinar os manifestos novamente.
5. Em `catalog/hardening.json`, adicione `TAG` ao `title`, ao `summary` e ao `breaks` de cada item.
6. Confira o trabalho:

   ```sh
   node scripts/check-locales.mjs TAG
   cargo nextest run -p ibexwall-proto
   ```

   Os dois listam o que está faltando.

O aplicativo encontra um idioma pelo nome da pasta em `ui/locales`, e o seletor de idioma mostra cada idioma pelo próprio nome.

O menu da bandeja e as notificações do agente de sessão estão em `ui/src-tauri/src/lib.rs` e `crates/ibexwall-agent/src/main.rs`. Adicione um ramo para o seu idioma em cada um.

Para melhorar um idioma existente, edite os arquivos dele nos mesmos lugares e execute as mesmas verificações.

## Regras para o texto

Os arquivos de texto usam o formato Fluent. Siga estas regras e o verificador não reclamará.

- Mantenha todas as `{ $variable }`. Você pode movê-las dentro da frase.
- Uma escolha, como `{ $n -> [one] ... *[other] ... }`, precisa colocar cada variante em uma linha própria. Caso contrário, o Fluent descarta a mensagem inteira sem avisar. O verificador aponta isso.
- Não traduza nomes de produtos, comandos, caminhos de arquivos, nomes de unidades nem qualquer coisa entre crases.
- Não use travessão nem meia-risca. Use vírgula, dois-pontos ou duas frases.
- Use a mesma palavra para a mesma ideia em todos os lugares (firewall, snapshot, hardening). O glossário de cada idioma é a escolha já feita no `ui.ftl` dele; leia-o antes de começar.
- Mantenha o tom calmo, simples e curto. Diga o que acontece e o que a pessoa pode fazer.

## Enviar

Envie o seu trabalho como um pull request. Todo commit precisa de uma assinatura DCO (`git commit -s`); veja [Contribuir](/pt-br/contributing/). Se tiver dúvida sobre um termo, abra o pull request mesmo assim e pergunte nele.
