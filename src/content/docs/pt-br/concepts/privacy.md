---
title: "Privacidade"
description: "O IbexWall não tem telemetria; esta página diz o que ele guarda, onde e como você pode conferir."
sidebar:
  order: 3
---

O IbexWall não envia nada sobre você para lugar nenhum. Não há contas, nem análise de uso, nem contato com servidores do fabricante. Algo só sai da máquina quando você pede, por exemplo uma consulta DNS que você faz ou uma atualização de pacote que você executa.

## O que o resolvedor guarda

Quando você liga o DNS seguro, o resolvedor vê todos os nomes que o seu computador consulta. Ele não anota esses nomes. Guarda apenas contadores: domínios bloqueados pela lista, tentativas de usar outros servidores DoH, consultas encaminhadas com criptografia e falhas do upstream. A tela DNS seguro os mostra em "Desde que o resolvedor iniciou" e diz "Apenas contadores. O IbexWall não registra quais domínios você consulta."

O código é testado para isso: um teste verifica que o tratamento das consultas não registra nomes.

## O que o monitor de conexões guarda

Apps e rede registra qual programa se conectou para onde e quantas vezes. Guarda contagens e horários, nunca o que foi enviado. Tudo o que aparece fica neste computador.

## O que um assistente de IA vê

Um assistente que você conecta vê apenas o que os escopos dele permitem. Nomes, endereços, nomes de redes e pastas pessoais são substituídos por pseudônimos estáveis antes que a resposta saia do IbexWall, e plugins sensíveis (o de VPN, por exemplo) ficam fechados para os assistentes por padrão. Veja [Conectar uma IA](/pt-br/guides/connect-an-ai/).

## Onde os dados ficam

- `/var/lib/ibexwall`: o estado do IbexWall, incluindo o banco de dados, os snapshots e a cadeia de auditoria.
- `/etc/ibexwall`: as suas configurações, como a do DNS seguro, as do firewall e o `mcp.toml`.
- `/run/ibexwall`: o socket de controle, recriado a cada inicialização.
- `/var/lib/ibexwall-mcp`: o diretório próprio do servidor MCP.
- `~/.local/state/ibexwall/mcp-audit.jsonl`: o registro do que o cliente de um assistente fez, na sua pasta pessoal.

Desinstalar mantém tudo isso até você expurgar. Veja [Desinstalar](/pt-br/guides/uninstall/).

## O que trafega pela rede

Apenas o que você escolheu ligar:

- Consultas DNS criptografadas ao provedor que você escolheu, por TLS, HTTPS ou QUIC.
- Downloads de listas de bloqueio do DNS seguro, somente por HTTPS.
- Consultas ao gerenciador de pacotes que alguns plugins fazem, por exemplo a verificação de atualizações. O plugin de vulnerabilidades conhecidas funciona offline, a partir do cache do próprio gerenciador de pacotes.
- Conexões que você abre ao servidor MCP, se ligar o acesso remoto. Ele fala apenas TLS.

A regra por trás disso é que nada sai da máquina em texto claro. Uma verificação na compilação falha diante de um endereço `http://` simples no código de produção e diante de qualquer serviço que escute na rede além dos dois conhecidos: o resolvedor no endereço de loopback `127.0.0.153` e o servidor MCP.

## Como conferir por conta própria

Você não precisa confiar na palavra de ninguém.

- O código-fonte está em [github.com/nubian-ibex/ibexwall](https://github.com/nubian-ibex/ibexwall). A proteção que faz a compilação falhar é `xtask/src/egress.rs`.
- Veja para onde o seu computador se conecta. A tela **Apps e rede** lista as conexões por programa, e as suas próprias ferramentas (um log de firewall ou `ss -tp`) mostram o resto.
- Execute `ibexctl audit verify` para confirmar que a cadeia de auditoria está íntegra.
- Leia as permissões de um plugin em **Plugins**. Nenhum dos plugins oficiais recebe acesso à rede.

:::note
O que um modelo de IA conectado faz com as respostas que recebe está fora do IbexWall. Prefira um modelo local para qualquer coisa além da segurança do sistema.
:::
