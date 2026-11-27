---
title: "DNS seguro"
description: "Criptografe suas consultas DNS, bloqueie domínios de rastreadores e malware e impeça que os navegadores contornem a proteção."
sidebar:
  order: 3
---

Seu computador pede a um servidor DNS que transforme nomes em endereços, geralmente o que a sua rede fornece, e esse servidor pode ver e alterar as respostas. O DNS seguro executa um pequeno resolvedor no seu computador que envia essas consultas a um provedor por uma conexão criptografada.

O DNS seguro funciona com o systemd-resolved e, a partir da 0.7.0, com o NetworkManager gravando o `/etc/resolv.conf` por conta própria. Em outras configurações, nada pode ser aplicado, e a tela avisa isso antes de você escolher qualquer coisa.

:::caution
Enquanto o DNS seguro estiver aplicado, não mude a forma como o computador trata o DNS: por exemplo, não remova nem desative o systemd-resolved, nem substitua o `/etc/resolv.conf`. Desfaça antes as mudanças do DNS seguro no **Histórico**. Caso contrário, o bloqueio ao DNS sem criptografia permanece e pode ser que nenhum nome seja resolvido. A partir da 0.7.0, a tela avisa isso e leva você ao Histórico.
:::

## Com o NetworkManager e sem o systemd-resolved

Algumas distribuições, entre elas o EndeavourOS, deixam o NetworkManager gravar o próprio `/etc/resolv.conf`. Nesse caso, o IbexWall acrescenta um único arquivo próprio, `/etc/NetworkManager/conf.d/50-ibexwall-dns.conf`, com uma [configuração global de DNS](https://networkmanager.dev/docs/api/latest/NetworkManager.conf.html) que aponta o sistema inteiro para o resolvedor local, e pede ao NetworkManager que a leia novamente. Desfazer a mudança, o mecanismo de segurança e a remoção do IbexWall apagam o arquivo e restauram o comportamento anterior.

Enquanto o DNS seguro estiver ligado ali, os servidores DNS e os domínios de busca que as suas redes e VPNs oferecem não são usados. Para nomes internos, adicione uma rota de DNS dividido em [Servidores próprios](#seus-próprios-servidores-dns-e-empresas) e escreva os nomes completos.

O IbexWall recusa, e explica o motivo, quando o arquivo não teria efeito ou entraria em conflito com outra configuração:

- o `/etc/resolv.conf` não é gravado pelo NetworkManager (um arquivo que você mantém, ou um link para outra coisa);
- `dns=` está definido com qualquer valor diferente de `default`, inclusive `dnsmasq`;
- `rc-manager=` entrega o `/etc/resolv.conf` a outra ferramenta ou o deixa sem gerenciamento;
- já existe outra configuração global de DNS.

## Ligar

Abra **DNS seguro**. A situação diz "O DNS seguro está desligado". Ligue o plugin no topo da tela e depois escolha as configurações nas abas: **Provedor**, **Listas de bloqueio**, **Proteção** e **Servidores próprios**. Um ponto em uma aba significa que ela tem uma mudança que você ainda não aplicou. As mudanças de todas as abas se somam na barra no rodapé ("2 mudanças prontas"); pressione **Revisar e aplicar** para ver o plano, aplicá-lo e mantê-lo. Nada muda até você aplicar, e a mudança pode afetar a sua rede, então você recebe uma contagem regressiva para mantê-la ou desfazê-la.

Quando funciona, a situação diz "Suas consultas DNS estão criptografadas".

### Escolher um provedor

- **Quad9:** não registra o endereço IP dos usuários.
- **Cloudflare:** trunca os endereços IP e os apaga em até 25 horas.
- **AdGuard DNS:** não processa dados pessoais, apenas estatísticas gerais de uso.
- **DNS4EU (protective):** consulte a documentação de privacidade do provedor.

Cada um mostra a sua jurisdição. Leia a política do próprio provedor antes de confiar nesses resumos.

### Escolher como as consultas são criptografadas

DNS sobre TLS é o recomendado. DNS sobre HTTPS, DNS sobre HTTPS com HTTP/3 e DNS sobre QUIC também são oferecidos.

### Bloqueio

Escolha uma lista de bloqueio, ou Nenhuma: HaGeZi (Light, Normal, Pro, Pro++, Ultimate), OISD (small, big) ou StevenBlack unified hosts. A HaGeZi Pro é a que os autores recomendam; a Ultimate pode quebrar sites. A tela parte do que está aplicado agora, então depois de uma mudança você vê o provedor e a lista escolhidos. As listas ficam em `/var/lib/ibexwall-dns/blocklists` e são baixadas por HTTPS, conferidas nome por nome e substituídas de uma só vez, então um download que falha ou vem vazio nunca substitui uma lista que funciona.

### Recusar DNS sem criptografia

Quando ligado, os programas não conseguem enviar consultas DNS em claro (porta 53) ou DoT (porta 853) por fora do DNS seguro. O loopback continua aberto. O DNS sobre HTTPS na porta 443 não pode ser bloqueado por inteiro, então o IbexWall também recusa no resolvedor os endpoints DoH conhecidos.

### Impedir que os navegadores contornem a proteção

Com a sua aprovação, o IbexWall grava a política de navegador que impede Firefox, Chrome, Chromium, Brave e Edge de usar os próprios servidores DoH. Só os navegadores instalados neste computador são afetados, e desfazer a mudança remove a política.

## Portais cativos

Páginas de login de hotéis e aeroportos costumam bloquear a conexão criptografada, então a página pode não carregar. O IbexWall detecta o portal e o agente mostra uma notificação com os passos: desligue "Recusar DNS sem criptografia", faça o login e depois ligue de novo. O IbexWall nunca retira a proteção por conta própria, então um portal falso não consegue enfraquecer o seu computador.

## Seus próprios servidores DNS e empresas

Escolha **Usar meus servidores em vez de um provedor** para usar o roteador, o servidor da empresa ou o da sua VPN. Informe o primeiro servidor como um endereço IP, um segundo opcional e diga como ele é acessado: criptografado (DNS sobre TLS, com o nome do certificado) ou, para um servidor da sua própria rede, sem criptografia. O IbexWall recusa DNS sem criptografia para um endereço público e avisa quando um servidor local recebe consultas sem criptografia.

Para o **DNS dividido** (split DNS), liste os domínios internos (por exemplo, os da sua empresa) e o servidor que responde por eles. Esses nomes vão para esse servidor; todo o resto usa os servidores acima.

Se a sua rede oferece servidores DNS próprios, a tela os lista e não faz nada com eles até você escolher um.

## Um dnscrypt-proxy já existente

Se as suas consultas já saem do computador criptografadas pelo dnscrypt-proxy, o IbexWall o reconhece pela configuração e pelo systemd, informa isso e não mexe nele. Se ele estiver em execução, mas o seu sistema não o usar, o IbexWall avisa e não sugere nada.

## Conferir se funciona

A tela mostra contadores desde que o resolvedor iniciou: domínios bloqueados pela lista, tentativas de usar outros servidores DoH, consultas encaminhadas com criptografia e falhas do upstream. Ele registra apenas contagens, nunca quais domínios você consulta. `resolvectl status` mostra qual servidor o seu sistema usa; só com o NetworkManager, o `/etc/resolv.conf` lista `127.0.0.153`.

Se o resolvedor morrer, ele é reiniciado. Depois de três falhas em 60 segundos, um mecanismo de segurança remove a imposição e restaura o resolvedor do sistema, para que você continue com a resolução de nomes. Uma mudança que não for confirmada a tempo também é desfeita.

## Desligar

Desfaça pelo [Histórico](/pt-br/concepts/plans-and-rollback/) a mudança que o ligou. Isso remove os arquivos que o IbexWall adicionou e restaura o resolvedor do sistema. O interruptor no topo da tela liga ou desliga o próprio plugin de DNS seguro; desfaça a mudança primeiro, para que o sistema seja restaurado antes de o plugin parar.
