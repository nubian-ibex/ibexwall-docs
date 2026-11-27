---
title: "Conectar uma IA"
description: "Deixe um assistente de IA ler o estado da sua segurança e sugerir mudanças, sem nunca poder aplicar uma."
sidebar:
  order: 4
---

O IbexWall pode conversar com um assistente de IA por meio do Model Context Protocol (MCP). O assistente pode ler sua pontuação e seus achados e, se você permitir, mostrar o que uma mudança faria ou deixar uma sugestão. Ele não pode aplicar, aprovar nem desfazer nada. Só você pode, com a sua senha.

Isso precisa do pacote `ibexwall-mcp`.

## Conectar um programa

1. Abra **Conectar uma IA**.
2. Escolha nos cartões o programa que você usa: Claude Code, OpenCode, VS Code, Cursor ou Gemini CLI. Cada cartão informa se ele também consegue acessar um servidor em outra máquina; o Gemini CLI não consegue, porque o arquivo de configurações dele não tem uma forma documentada de manter a chave fora do arquivo.
3. Copie o texto mostrado e coloque-o no arquivo que a tela indica para aquele programa.
4. Escolha o que ele pode fazer.

Sem uma escolha, uma IA só pode ler sua pontuação e seus achados. As três opções são:

- **Somente ler:** sua pontuação, os achados e os eventos recentes, e nada mais.
- **Ler e planejar:** também mostra o que uma mudança faria, sem fazê-la.
- **Ler, planejar e sugerir mudanças:** também deixa uma sugestão para você aprovar ou rejeitar.

O usuário que executa o programa precisa estar no grupo `ibexwall-assistants` e depois entrar na sessão novamente:

```sh
sudo usermod -aG ibexwall-assistants $USER
```

Na linha de comando, `ibexctl mcp config claude-code` mostra o trecho de configuração e a seção correspondente de `/etc/ibexwall/mcp.toml`. Os outros nomes são `opencode`, `vscode`, `cursor` e `gemini-cli`. O Cursor lê `~/.cursor/mcp.json` (ou `.cursor/mcp.json` em um projeto) e o Gemini CLI lê `~/.gemini/settings.json`. Acrescente `--with-proposals` para incluir sugestões. Mostrar o trecho não exige o daemon e não altera nada.

## O que um assistente vê

Nomes, endereços, nomes de redes Wi-Fi e pastas pessoais são substituídos por pseudônimos estáveis antes que o assistente os veja. O texto que vem de fora, como um domínio ou o nome de um programa, é marcado como não verificado, para que não possa se passar por uma instrução. Plugins sensíveis ficam fechados por padrão, e as respostas têm limite de tamanho e de frequência.

Tudo o que os escopos permitem ainda vai para o modelo que você conectou. Prefira um modelo local para qualquer coisa além da segurança do sistema.

Cada chamada que um assistente faz é gravada em `~/.local/state/ibexwall/mcp-audit.jsonl` antes de ser executada. Confira que nenhuma linha foi removida com:

```sh
ibexwall-mcp --verify-log
```

## Revisar as sugestões

As sugestões aparecem na tela **Assistente de IA**, marcadas como "Sugerida por CLIENT (uma IA)", com as operações exatas que mudariam. A explicação do próprio assistente aparece como texto "Escrito pela IA, não verificado pelo IbexWall", então leia o plano, não as palavras.

Pressione **Aprovar e aplicar** ou **Rejeitar**. Se o plano mudou desde que foi sugerido, nada é aplicado e você é orientado a pedir que seja sugerido de novo. As sugestões expiram depois de um dia, e mudanças que não podem ser desfeitas nunca são aceitas. No máximo 20 podem ficar aguardando, e 8 por cliente.

```sh
ibexctl proposals list
ibexctl proposals show ID
ibexctl proposals approve ID
ibexctl proposals reject ID
```

## Acesso remoto por HTTPS

Desligado por padrão. Quando ligado, um assistente em outro computador pode se conectar, mas apenas por TLS e apenas com uma chave que você cria. Não há modo sem criptografia.

1. Em **Conectar uma IA**, crie um certificado para os nomes ou endereços que o outro computador vai usar. Ele vale por um ano. A tela mostra a impressão digital SHA-256: confira-a no outro computador antes de confiar no certificado.
2. Crie uma chave: dê um nome, o que ela pode fazer e, se quiser, uma data de término. Copie-a agora. Ela é mostrada uma única vez, e o IbexWall guarda apenas um hash.
3. Escolha onde escutar (`127.0.0.1` mantém neste computador; `0.0.0.0` com uma porta deixa outros computadores entrarem) e ligue.
4. No outro computador, guarde a chave na variável de ambiente `IBEXWALL_MCP_TOKEN`.

Na linha de comando, `ibexctl mcp token --name "work laptop" --preset propose --expires 2027-01-31` cria uma chave e planeja a mudança que a deixa entrar, e `ibexctl mcp config claude-code --url https://HOST:PORT/mcp` mostra o trecho de configuração remota.

Para remover uma chave, pressione **Remover** ao lado dela e aplique a mudança. Ela para de funcionar na hora. Uma chave roubada funciona até ser removida ou expirar, então dê às chaves uma data de término.
