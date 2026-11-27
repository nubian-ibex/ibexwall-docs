---
title: "Firewall e apps"
description: "Controle quem pode chegar ao seu computador e quais programas podem se conectar à rede."
sidebar:
  order: 2
---

O IbexWall tem dois controles separados. O **Firewall** decide quais conexões de outros computadores podem entrar. **Apps e rede** decide quais dos seus programas podem sair.

## O firewall de entrada

A tela Firewall trabalha por meio do firewall que o seu sistema já usa. Se o firewalld ou o ufw estiver em execução, o IbexWall pede a ele que faça a mudança, então a regra também aparece naquela ferramenta. A tela diz "Gerenciado por firewalld" ou "Gerenciado por ufw". Sem nenhum dos dois, ela pode oferecer a proteção própria na `table inet ibexwall`.

Os controles do firewall começam desligados. A tela diz "Os controles do firewall estão desligados" e um botão os liga. Ler o estado atual funciona das duas formas.

### O firewall instalado pelo sistema está desligado

O Ubuntu vem com o ufw instalado e desligado, e alguns sistemas têm o firewalld instalado, mas desativado. A tela então diz "O firewall está desligado", com um interruptor que mostra o estado real do firewall. O IbexWall o liga pelo próprio gerenciador (`ufw enable`, ou ativando e iniciando o `firewalld.service`), então `ufw status` e `firewall-cmd --state` concordam. Primeiro ele libera os serviços TCP que estão escutando em todos os endereços, para que uma sessão SSH continue funcionando; desmarque "Manter acessível o que está escutando" para pular isso. Você tem a contagem regressiva habitual para manter ou desfazer a mudança, e desfazer desliga o gerenciador novamente.

Na linha de comando: `ibexctl plan net.firewall --set enable_manager=true`. Para desligar um ufw ou firewalld em execução, planeje `disable_manager=true`; pedir os dois no mesmo plano é recusado, e também é recusado desligar a proteção própria do IbexWall (desfaça a mudança que a ligou).

Ligar um firewall mantém todos os serviços TCP que escutam em um endereço que não é de loopback, e sempre a porta para a qual o sshd está configurado, para que uma sessão remota continue funcionando. Um plano que também pede algo inválido, como uma porta acima de 65535, falha por inteiro em vez de ligar o firewall e descartar o pedido.

### Proteção básica

Se nada estiver filtrando as conexões de entrada, a tela mostra "O firewall está desligado" e oferece **Ligar a proteção básica**. Ela recusa conexões de outros computadores, exceto:

- conexões que você iniciou,
- tráfego local,
- configuração de rede (DHCP, ICMP),
- os serviços que estão escutando agora, se você mantiver marcado "Manter acessível o que está escutando", para que a sua sessão atual continue funcionando.

As interfaces de contêineres e de VPN são deixadas em paz. Como isso pode afetar a sua rede, você recebe uma contagem regressiva de confirmação depois de aplicar.

### Portas e serviços permitidos

Adicione uma porta (de 1 a 65535, TCP ou UDP) ou um nome de serviço (letras, números, hífens e sublinhados, por exemplo `http`) e remova-os das listas de portas e serviços permitidos. Cada mudança é um plano que você revisa e pode desfazer.

A tela também mostra os programas que escutam em todos os endereços e as regras que ela leu, mas não edita.

Remover a porta ou o serviço usado pelo seu servidor SSH, ou mudar para o perfil Viagem, cortaria novos logins por SSH, então o plano é recusado. Se for isso mesmo que você quer, acrescente `confirm_ssh_cut=true` ao plano, por exemplo `ibexctl plan net.firewall --set remove=22/tcp --set confirm_ssh_cut=true`; a contagem regressiva habitual ainda o desfaz caso você perca a sessão.

Alguns sistemas já permitem um intervalo inteiro. A zona do Fedora Workstation, por exemplo, permite as portas de 1025 a 65535, então uma porta como a 9099 não precisa de regra: o IbexWall diz "already allowed by port 1025-65535/tcp" em vez de adicionar uma, e a tela lista o intervalo entre as regras que não edita. As portas abaixo de 1025 são as que precisam de uma regra ali.

### Perfis de rede

Com o firewalld, um perfil define o quanto uma rede pode ver deste computador: Casa, Trabalho, Pública ou Viagem. O perfil Viagem não deixa nada entrar sem ser pedido e também fecha o SSH. O IbexWall lista as suas redes, sugere um perfil e avisa sobre Wi-Fi aberta. Os perfis precisam do firewalld; com o ufw ou com a tabela do próprio IbexWall, eles ficam indisponíveis.

Na linha de comando:

```sh
ibexctl firewall status
ibexctl firewall allow 8080/tcp
ibexctl firewall allow service:http --yes
ibexctl firewall deny 8080/tcp
ibexctl firewall profile
ibexctl firewall profile travel --yes
```

Sem `--yes`, o comando mostra o plano e não aplica nada.

## Controle de rede por programa

O monitor de conexões observa qual programa se conecta para onde. Ele roda depois da instalação. Se estiver desligado, a tela Apps e rede diz "O monitor de conexões está desligado" e oferece **Ligar o monitor de conexões** (ele pede a sua senha); `ibexctl apps monitor on` e `ibexctl apps monitor off` fazem o mesmo. Se você o desligar, ele permanece desligado depois das atualizações.

A tela Apps e rede lista os programas a partir da primeira conexão e mostra para onde cada um se conecta, com contagens e horários. Cada programa tem um modo:

- **Permitir:** acesso livre à internet.
- **Monitorar:** acesso livre, mas tudo fica registrado.
- **Perguntar:** você decide a cada destino novo.
- **Bloquear:** sem acesso à internet.

Um padrão vale para os programas sobre os quais ninguém decidiu. Defina-o, assim como o modo de qualquer programa, pela linha de comando:

```sh
ibexctl apps list
ibexctl apps default ask
ibexctl apps set APP_KEY block
```

Use a chave mostrada por `apps list`.

### Perguntar na primeira conexão

No modo Perguntar, o primeiro pacote de uma nova conexão é retido e aparece uma pergunta: "PROGRAM quer acessar a internet", com o destino, o programa e o endereço. Escolha **Permitir** ou **Bloquear** e por quanto tempo lembrar: sempre para este app, só para este destino ou só desta vez.

Se você não responder a tempo (30 segundos por padrão), a conexão segue. A contagem regressiva é mostrada. Você também pode responder com `ibexctl prompts list` e `ibexctl prompts answer ID allow --scope destination`.

Perguntar e Bloquear precisam que o monitor de conexões esteja em execução. Perguntar não consegue reter as conexões de um contêiner, então permita-as ou bloqueie-as. Se o monitor estiver desligado, a tela informa isso e nada é bloqueado.

### A notificação do agente

O agente de sessão, instalado com o pacote desktop, mostra a pergunta como uma notificação no seu desktop. Ele também avisa sobre um portal cativo, como descrito em [DNS seguro](/pt-br/guides/secure-dns/).

Para apps Flatpak, **Bloquear acesso à rede** usa uma sobreposição reversível do Flatpak. Funciona para apps Flatpak instalados para todo o sistema, não para instalações de um único usuário.

O interruptor sempre acompanha o próprio firewall. Enquanto ele está desligado, os controles de porta, serviço e perfil ficam ocultos, para que nada possa ser mudado sem um firewall em execução. Ligá-lo ou desligá-lo, como toda mudança, abre o painel de revisão: **Revisar** mostra exatamente o que mudaria (nada muda ainda), **Aplicar** executa a mudança e **Manter** encerra a contagem regressiva. Desligar um ufw ou firewalld em execução é uma mudança que você pode desfazer pelo Histórico, o que o liga novamente. A proteção nftables própria do IbexWall não tem um botão para desligar: desfaça a mudança que a ligou.
