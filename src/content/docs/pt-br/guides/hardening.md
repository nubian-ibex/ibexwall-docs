---
title: "Hardening"
description: "Escolha configurações recomendadas de kernel, rede, sistema de arquivos e módulos, revise-as e aplique-as em um único plano."
sidebar:
  order: 1
---

A tela **Hardening** lista 26 configurações tiradas de guias de segurança publicados, como o Linux Hardening Guide de madaidans, a documentação do kernel Linux e as recomendações da ANSSI para sistemas GNU/Linux. Para cada uma, você vê de onde ela vem e o que ela pode quebrar. Você marca as que quiser, revisa a mudança e aplica.

O topo da tela informa quantas já estão aplicadas, por exemplo "2 de 26 configurações recomendadas já estão aplicadas."

## As áreas

As configurações são agrupadas por área: Kernel, Memória, Arquivos e montagens e Rede. Cada uma mostra uma situação:

- **Aplicada:** a configuração já está como recomendado.
- **Não aplicada:** não está, e você pode marcá-la.
- **Não dá para saber:** o IbexWall não conseguiu ler o valor atual.

A aplicação passa pelo plugin responsável pela configuração: Endurecimento do kernel (`system.sysctl`) para parâmetros do kernel, Módulos do kernel (`system.modules`) para bloqueios de módulos e Montagens temporárias (`system.mounts`) para `/tmp`.

## Níveis de risco

Toda configuração tem um de três rótulos:

- **Risco baixo:** sem efeito conhecido no uso normal.
- **Pode afetar alguns programas:** um programa que você usa pode se comportar de forma diferente.
- **Pode quebrar coisas:** espere que algo pare de funcionar. Leia antes o que ela pode quebrar.

Uma configuração que pode quebrar algo mostra uma linha "Pode quebrar". Exemplos da lista:

- Desligar sandboxes sem privilégios (user namespaces) faz parar o Flatpak, as sandboxes do Chromium e do Firefox, contêineres sem root e muitos AppImages.
- Bloquear sistemas de arquivos de rede ou o Bluetooth faz parar tudo o que os usa.
- Não executar programas a partir de `/tmp` pode fazer parar instaladores e ferramentas que descompactam ali.
- Descartar pacotes com endereço de origem forjado pode quebrar algumas VPNs e máquinas com várias rotas de rede.
- Ignorar anúncios de roteador IPv6 pode parar o IPv6 na maioria das redes domésticas.
- Restringir o eBPF a administradores faz parar ferramentas que carregam eBPF sem privilégios. O próprio IbexWall não é afetado.

Uma configuração, a que proíbe carregar outro kernel com o sistema em execução (`kexec`), não pode ser desfeita até a próxima reinicialização. A descrição dela diz isso.

## O que já vem marcado

Quando você abre a tela, o IbexWall marca as configurações recomendadas que ainda faltam, que são as marcadas como risco baixo ou apenas "pode afetar alguns programas" e que os guias aconselham para a maioria dos computadores. Quinze das 26 são recomendadas nesse sentido. As outras onze começam desmarcadas, incluindo todas as rotuladas como "Pode quebrar coisas". Você pode marcar ou desmarcar o que quiser.

## Aplicar em um único plano

1. Marque as configurações que quiser.
2. Pressione **Revisar a mudança**. O IbexWall monta um único plano para todas elas. Uma linha lembra quantas das suas escolhas podem afetar programas que você usa.
3. Leia a prévia e as notas de "O que isto pode afetar".
4. Pressione **Aplicar**, com o número de configurações no botão, e aprove com a sua senha.
5. Se uma mudança precisar de confirmação, pressione **Manter as alterações**. Caso contrário, ela é desfeita após a contagem regressiva.

Configurações que pertencem a plugins diferentes são aplicadas plugin por plugin. Se a mudança de um plugin não se mantiver, a tela diz "A mudança de ... não ficou, então o resto não foi aplicado."

## Bloqueios de algo que está em uso

Bloquear os sistemas de arquivos de rede, os sistemas de arquivos raros ou o Bluetooth é recusado enquanto algo depender deles: uma entrada em `/etc/fstab` (uma marcada como `noauto` não conta), um sistema de arquivos montado agora, ou um teclado ou mouse Bluetooth conectado. Bloquear um módulo NFS enquanto `/home` é uma montagem NFS faria a próxima inicialização parar no shell de emergência, então o plano informa o que o está usando. Se você tem certeza, planeje com `confirm_in_use=true`, por exemplo `ibexctl plan system.modules --set 'block=["bluetooth"]' --set confirm_in_use=true`.

## Desligar as senhas do SSH

`ibexctl plan system.ssh --set password_auth=false` é recusado a menos que alguma conta que possa entrar tenha uma chave autorizada, porque sem uma você não conseguiria entrar novamente. Ele também desliga o login keyboard-interactive, que ainda pediria a senha. No Ubuntu e no Debian, o AppArmor impede o plugin de ler `~/.ssh`, então ele não consegue ver as suas chaves: confira manualmente que uma chave funciona e depois acrescente `--set confirm_keys=true`.

## Desfazer

**Desfazer tudo** reverte tudo o que aquela aplicação fez. Você também pode desfazer uma única mudança pelo [Histórico](/pt-br/concepts/plans-and-rollback/).

## Mais sobre cada configuração

O site do projeto descreve cada configuração, com as fontes, em [ibexwall.com/hardening](https://ibexwall.com/hardening/). Cada linha no aplicativo também tem um link "Mais sobre esta configuração".
