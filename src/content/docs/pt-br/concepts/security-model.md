---
title: "Modelo de segurança"
description: "Quem pode fazer o quê no IbexWall, como os plugins são contidos e contra o que ele não protege."
sidebar:
  order: 4
---

O IbexWall executa um daemon como root, então vale a pena saber exatamente em que esse daemon confia e em que não confia.

## Quem pode fazer o quê

O daemon escuta em um socket Unix, `/run/ibexwall/core.sock`. Qualquer usuário local pode se conectar a ele, mas cada método é verificado pelo polkit, o mesmo sistema que mostra o pedido de senha no seu desktop. Se o polkit não puder responder, o pedido é recusado.

Uma ação que precisa de senha só a pede quando o programa que chama solicita isso. O aplicativo de desktop sempre solicita, então uma mudança mostra a janela de senha do seu desktop, e a resposta é mantida por alguns minutos. O `ibexctl` solicita quando é executado em um terminal (`--no-ask-password` desliga isso). O servidor MCP nunca solicita: uma sugestão que ele deixa ainda precisa que uma pessoa a aprove no aplicativo. Sem uma janela para exibir, como por SSH, a mudança responde que é necessária uma senha e nada acontece; use `sudo ibexctl` ali.

Um administrador pode permitir que contas escolhidas mudem o IbexWall sem digitar senha: adicione-as ao grupo `ibexwall-admins` (`sudo gpasswd -a NAME ibexwall-admins`). Uma regra do polkit dá a esse grupo todas as ações do IbexWall, menos a do provedor de políticas. O grupo vem vazio, então nada muda até alguém ser adicionado, e remover uma conta retira o acesso.

As ações do polkit que o IbexWall define são:

- `com.ibexwall.read`: ler status, achados e eventos. Permitida para a sessão de desktop ativa.
- `com.ibexwall.plan`: simular uma mudança. Permitida para a sessão de desktop ativa.
- `com.ibexwall.apply`: aplicar e confirmar mudanças. Exige a senha de um administrador.
- `com.ibexwall.rollback`: desfazer mudanças. Exige a senha de um administrador.
- `com.ibexwall.plugins.manage`: ligar ou desligar plugins. Exige a senha de um administrador.
- `com.ibexwall.apps.decide`: responder a uma pergunta "quer acessar a internet". Permitida para a sessão ativa.
- `com.ibexwall.proposals.create`: criar uma proposta de mudança, para assistentes. Permitida para a sessão ativa.
- `com.ibexwall.proposals.decide`: aprovar ou rejeitar uma proposta. Exige a senha de um administrador.
- `com.ibexwall.export`: exportar configuração e dados. Permitida para a sessão ativa.
- `com.ibexwall.policy.provider`: fornecer a política da organização. Não é concedida a usuários de desktop.

Como a pergunta "quer acessar" e a fila de propostas são permitidas para a sessão ativa, um assistente pode deixar uma sugestão, mas só um administrador autenticado pode aprová-la.

## O grupo dos assistentes

Os usuários que executam um assistente de IA são adicionados ao grupo `ibexwall-assistants`. Uma regra do polkit dá a esse grupo três ações: ler, planejar e criar propostas. Nada mais. Aplicar, reverter, gerenciar plugins e decidir uma proposta continuam atrás de uma senha. Remover o usuário do grupo retira o acesso. Os detalhes estão em [Conectar uma IA](/pt-br/guides/connect-an-ai/).

## Os plugins propõem, o núcleo executa

Um plugin roda como um processo próprio, em uma unidade isolada, e só pode descrever uma mudança. O núcleo a confere com o manifesto assinado do plugin:

- Arquivos só podem ser escritos nas pastas listadas, sem seguir links simbólicos.
- Os comandos são executados com uma lista fixa de argumentos tirada do manifesto, sem shell e sem inserir texto vindo do plugin.
- Parâmetros do kernel e nomes de regras de firewall ficam limitados ao que o manifesto lista.

As unidades do systemd dos plugins são geradas a partir dos manifestos, nunca obtidas do próprio plugin. Um manifesto adulterado falha na verificação da assinatura e é recusado.

## Confinamento com AppArmor e SELinux

Além do isolamento do systemd, o IbexWall distribui políticas para os programas mais expostos a entradas não confiáveis.

- **Resolvedor:** os diretórios dele, a porta 53 no loopback, TLS de saída e nenhuma execução de programas.
- **Servidor MCP:** os diretórios dele, o socket de controle e um socket TCP em escuta. Ele não pode aplicar uma mudança, e a política não permite isso.
- **Plugins:** ler o sistema, manter o próprio socket e não escrever nada. O AppArmor nega explicitamente a leitura de `.ssh` e `.gnupg`.

O daemon só é confinado sob o AppArmor, com um perfil gerado a partir dos manifestos dos plugins. Sob o SELinux, ele permanece no domínio de serviços do sistema, porque uma política que listasse cada arquivo que ele pode corrigir não acrescentaria proteção que planos, snapshots, polkit e os manifestos já não dão.

Os perfis do AppArmor são anexados pelas unidades, então um programa que você mesmo inicia, como um servidor MCP executado via stdio pelo cliente de um assistente, não é confinado. O Arch não distribui nenhuma política.

## Contra o que não há proteção

O IbexWall não promete proteção total.

- **Um invasor que já tem root.** O root pode parar o daemon, editar o registro de auditoria e remover a tabela do firewall. O IbexWall defende a fronteira entre os programas do usuário e o sistema, não contra o dono do sistema.
- **Comprometimento do kernel, acesso físico e implantes de firmware.** O IbexWall relata o Secure Boot e a postura relacionada, mas não pode se defender deles.
- **Contornos de eBPF.** Como em qualquer firewall de host, existem formas de contorno. O IbexWall combina eBPF com nftables e documenta os limites.
- **Um cliente DNS com resolvedor criptografado próprio.** Um aplicativo com o próprio cliente DoH e um endpoint que o IbexWall não conhece ainda pode contornar o bloqueio no nível do DNS.
- **Usuários locais hostis em uma máquina compartilhada.** As regras de permissão pressupõem um único usuário de desktop. O endurecimento de servidores multiusuário não faz parte da versão 1.0.
- **Um assistente enganoso.** Um modelo pode escrever uma justificativa convincente para uma mudança ruim. É por isso que você aprova o plano, não as palavras.

Relate uma vulnerabilidade de forma privada pelos [GitHub Security Advisories](https://github.com/nubian-ibex/ibexwall/security/advisories/new).
