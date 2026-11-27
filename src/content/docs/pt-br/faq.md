---
title: "Perguntas frequentes"
description: "Respostas curtas sobre o que o IbexWall faz, o que ele guarda e como se comporta."
sidebar:
  order: 20
---

## O IbexWall envia dados para algum lugar?

Não. Não há telemetria, nem conta, nem análise de uso. Algo só sai da máquina se você pedir, como uma consulta DNS criptografada ou o download de uma lista de bloqueio. Veja [Privacidade](/pt-br/concepts/privacy/).

## Ele pode quebrar meu sistema?

Qualquer configuração de segurança pode quebrar algo, e o IbexWall diz o quê antes de você aplicar. Toda mudança cria um snapshot antes e pode ser desfeita pelo Histórico. Mudanças que poderiam cortar a sua rede se desfazem sozinhas se você não as confirmar. Veja [Planos e reversão](/pt-br/concepts/plans-and-rollback/).

## Ele substitui o meu firewall?

Não. Com o firewalld ou o ufw em execução, o IbexWall pede que essa ferramenta faça a mudança. Sem nenhum dos dois, ele pode oferecer uma proteção básica na própria tabela nftables. Ele nunca edita os arquivos da sua distribuição nem as tabelas de outro programa.

## Preciso da linha de comando?

Não. A janela faz tudo. O `ibexctl` existe para quem prefere um terminal ou quer scripts.

## Quais distribuições funcionam?

Fedora, Ubuntu 24.04 e 26.04, Debian e Arch Linux. Veja [Instalar](/pt-br/getting-started/install/).

## O que significa a pontuação?

É um número de 0 a 100: o peso das verificações em dia, dividido pelo peso das verificações que se aplicam ao seu computador. Verificações que não podem ser avaliadas não contam a favor nem contra. Veja [Primeira execução](/pt-br/getting-started/first-run/).

## Por que a minha pontuação mostra verificações não avaliadas?

Ou o plugin por trás de uma verificação está desligado, ou o seu sistema não fornece a informação ao IbexWall. Ligar mais plugins avalia mais. Veja [Plugins](/pt-br/concepts/plugins/).

## É seguro deixar um assistente de IA se conectar?

Um assistente pode ler o seu status e, se você permitir, sugerir mudanças. Ele não pode aplicar, aprovar nem desfazer nada, e você aprova o próprio plano, não as palavras do assistente. O que os escopos permitem ainda vai para o modelo que você conectou. Veja [Conectar uma IA](/pt-br/guides/connect-an-ai/).

## O que acontece se o daemon travar?

A rede continua funcionando, porque o IbexWall falha aberto. Na próxima inicialização, uma mudança que estava sendo aplicada é revertida.

## Ele me protege de um invasor que tem root?

Não. Um invasor com root pode desativar o IbexWall. Veja [Modelo de segurança](/pt-br/concepts/security-model/).

## Quais idiomas o aplicativo fala?

Inglês, português (Brasil), espanhol, francês e alemão. Ele segue o idioma do sistema, a menos que você escolha um em Configurações. Veja [Traduzir](/pt-br/contributing/translating/) para adicionar outro.

## Ele funciona offline?

As verificações, sim. O DNS seguro, as atualizações de listas de bloqueio e tudo o que acessa o exterior precisam de conexão, e o plugin de vulnerabilidades conhecidas funciona a partir do cache do próprio gerenciador de pacotes.

## Minhas mudanças sobrevivem a uma atualização?

Sim. As mudanças já feitas, o seu Histórico e o seu firewall permanecem. Veja [Instalar](/pt-br/getting-started/install/).

## O que acontece com os meus dados se eu desinstalar?

Eles permanecem até você expurgá-los. Veja [Desinstalar](/pt-br/guides/uninstall/).

## É gratuito?

Sim. O IbexWall é software livre e de código aberto sob a licença GPL-3.0-or-later. O código está em [github.com/nubian-ibex/ibexwall](https://github.com/nubian-ibex/ibexwall).
