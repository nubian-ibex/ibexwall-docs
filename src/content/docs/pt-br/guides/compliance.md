---
title: "Conformidade"
description: "Informe quais controles técnicos de uma norma esta máquina atende, quais não atende e quais precisam de uma pessoa."
sidebar:
  order: 2
---

A tela **Conformidade** responde a uma pergunta por norma: quais dos seus controles técnicos esta máquina atende agora, quais não atende e quais um software não consegue decidir.

Conformidade significa que os controles técnicos mapeados valem nesta máquina. Nunca é uma certificação. A certificação vem de uma auditoria independente, que também cobre processos, pessoas e um escopo que nenhum programa em execução em um único computador consegue enxergar. Todas as telas e todas as exportações dizem isso.

## Estados dos controles

Cada controle de uma norma fica em um de seis estados:

- **Conforme:** todas as verificações exigidas passaram e estão atualizadas.
- **Não conforme:** pelo menos uma verificação exigida falhou.
- **Não avaliado:** uma verificação exigida está ausente, desatualizada ou é desconhecida. Isso nunca conta como aprovação.
- **Precisa de atestação:** o controle é organizacional, então um software não pode decidi-lo. Uma pessoa registra uma declaração, um responsável e uma validade.
- **Não se aplica:** todas as verificações exigidas dizem isso.
- **Com exceção:** um risco que um responsável nomeado aceitou, com uma data de validade. É mostrado à parte e nunca conta como conforme. Uma exceção expirada volta ao estado real.

Uma norma mostra a contagem de cada estado, nunca um único percentual que esconda os grupos não avaliados e de atestação.

## Como funciona

Um perfil mapeia uma norma para as verificações que o produto já executa. O núcleo avalia os resultados armazenados das verificações em relação ao perfil, às atestações e às exceções. Ele não produz nenhum efeito novo no sistema: um controle reprovado apenas leva ao plano do plugin responsável por ele, e esse plano passa pela revisão, pelo snapshot, pela aprovação e pela reversão normais.

Desconhecido nunca é aprovação. Uma verificação que não foi executada, que não conseguiu ler sua entrada ou que é mais antiga que o limite de atualidade torna o controle não avaliado. Textos licenciados nunca são copiados: cada controle tem a redação do próprio IbexWall, o número de referência, uma URL e a data em que foi consultado.

## As normas do primeiro lançamento

Cada norma é descrita, com seus limites honestos, no site do projeto em [ibexwall.com/compliance](https://ibexwall.com/compliance/).

- **IbexWall Baseline** é o conjunto recomendado pelo próprio projeto, mapeado direto para as verificações. Sem texto licenciado, e é o padrão que o aplicativo mostra primeiro.
- **LGPD (Lei 13.709/2018)** mapeia o artigo 46, com o art. 6º VII e o art. 49. A lei não nomeia nenhum controle técnico, então este mapeamento é a leitura do IbexWall, declarada com clareza.
- **CMN 4.893/2021**, alterada pela CMN 5.274/2025, mapeia o artigo 3º, parágrafo 2º, ampliado para 14 itens pela alteração. Nove itens são automatizados; os outros cinco são organizacionais e trazem um controle de atestação.
- **NIST SP 800-53 Rev. 5** e **NIST SP 800-171 Rev. 3** mapeiam o subconjunto do host. Ambos são públicos, e o NIST publica os catálogos em OSCAL.
- **ISO/IEC 27001:2022** mapeia os controles do tema 8 do Anexo A que um host consegue demonstrar, apenas por número e título.

Os CIS Benchmarks não são mapeados nativamente: a página de certificação do CIS afirma que um produto que incorpora um Benchmark precisa de certificação do CIS antes de qualquer venda, distribuição ou divulgação. Executar o conteúdo OpenSCAP da distribuição continua possível, por escolha sua. DISA STIG, ANSSI-BP-028 e outros conteúdos OpenSCAP são acessados por meio do `system.openscap`, não mapeados pelo IbexWall.

## Atestação e exceções

Controles organizacionais precisam de uma pessoa. No controle, registre uma declaração, um responsável e uma data de validade. O estado passa a conforme enquanto a atestação estiver vigente e volta a precisar de atestação quando ela expirar.

Uma exceção registra um risco aceito, com um responsável e uma validade. É mostrada à parte e nunca conta como conforme.

## Exportar

Na linha de comando, `ibexctl compliance export "IbexWall Baseline"` grava um relatório assinado; `--format csv` e `--format oscal` entregam a mesma evidência em CSV e em OSCAL Assessment Results. O relatório assinado traz a data, a versão do perfil, o estado de cada controle, os resultados brutos das verificações, as atestações e a ponta da cadeia de auditoria, e é lacrado com uma chave do dispositivo, de modo que uma cópia adulterada falha na verificação.

## A linha de comando

```sh
ibexctl compliance list
ibexctl compliance show "IbexWall Baseline"
ibexctl compliance export "IbexWall Baseline"
```

Os perfis são arquivos YAML em `/usr/lib/ibexwall/profiles`; os arquivos de um operador em `/etc/ibexwall/profiles` se sobrepõem aos distribuídos com o mesmo nome.
