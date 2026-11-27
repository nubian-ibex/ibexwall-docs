---
title: "Primeira execução"
description: "Abra o IbexWall, leia a pontuação e faça a sua primeira mudança com segurança."
sidebar:
  order: 2
---

## Abrir o aplicativo

Abra o **IbexWall** pelo menu de aplicativos. A janela mostra uma barra lateral com Visão geral, Plugins, Segurança do sistema, Histórico e Configurações, além das telas de DNS seguro, Apps e rede, Firewall, Hardening, o assistente de IA e Conectar uma IA. A linha no rodapé da barra lateral fica sempre visível e informa o estado do serviço: "Proteção ativa" quando a segurança do sistema está boa, "Serviço em execução" quando ainda não está, e assim por diante até "O serviço não responde".

Na primeira vez que você abre o aplicativo, uma breve tela de boas-vindas explica como funciona o pedido de senha, faz uma primeira verificação, oferece ligar as proteções recomendadas com uma única senha, lista os programas de que algumas proteções ainda precisam (com o comando para instalá-los) e menciona o que muda em um computador gerenciado pela sua organização. Em Configurações, você pode mostrá-la novamente.

Se a janela disser que não consegue falar com o serviço do IbexWall, nada se perdeu: suas proteções continuam funcionando, a janela só não consegue ler o estado delas. Veja [Solução de problemas](/pt-br/guides/troubleshooting/).

## A pontuação

A Visão geral abre com "Vamos verificar seu computador" até que uma verificação tenha sido feita. Pressione **Verificar agora**. A verificação apenas lê o sistema e não altera nada.

A pontuação é um número de 0 a 100. Cada verificação tem um peso que depende da sua severidade (Informação, Baixa, Média, Alta ou Crítica). A pontuação é a soma dos pesos das verificações em dia, dividida pelos pesos das verificações que se aplicam a este computador.

Abaixo da pontuação, cartões agrupam os resultados: Inicialização segura, Disco criptografado, Firewall, Limites dos programas, Acesso de administrador, Exposição na rede e Atualizações e firmware.

## Não avaliado

Uma verificação pode estar **Ainda não avaliado** ou **Não se aplica aqui**. A primeira significa que o IbexWall ainda não consegue julgá-la, por exemplo porque o plugin por trás dela está desligado ou o sistema não oferece a informação. A segunda significa que a verificação não faz sentido neste computador.

Nenhuma das duas conta a favor nem contra a sua pontuação. A Visão geral informa quantas verificações não podem ser avaliadas. Você pode ligar mais plugins para avaliar mais; veja [Plugins](/pt-br/concepts/plugins/).

## Segurança do sistema

Abra **Segurança do sistema** para ver todas as verificações, o que cada uma significa e quanto vale. Cada verificação mostra sua situação (Em dia, Atenção, Não se aplica aqui ou Ainda não avaliado), sua severidade e uma recomendação quando algo precisa de atenção. A mesma página explica como a pontuação é calculada.

## Fazer a primeira mudança

Escolha uma recomendação pequena e de baixo risco. Como exemplo, pegue uma configuração de [Hardening](/pt-br/guides/hardening/).

1. **Escolha.** Marque as configurações que quiser ou escolha a mudança na tela correspondente. Uma barra no rodapé da janela mostra quantas mudanças estão prontas, por exemplo "3 mudanças prontas". Nada mudou ainda.
2. **Revise.** Pressione **Revisar e aplicar**. Um painel se abre à direita com três etapas numeradas: Revisar, Aplicar e Manter. Revisar lista os arquivos, unidades ou regras de firewall exatos que a mudança toca, a prévia da diferença e "O que isto pode afetar". Um ponto de restauração é criado antes de qualquer alteração. Pressione **Fechar** para sair sem alterar nada.
3. **Aplique.** Pressione **Aplicar**. O sistema pede sua senha pela janela habitual do desktop, porque aplicar exige um administrador.
4. **Mantenha.** Se a mudança puder afetar a sua rede, o painel faz uma contagem regressiva. Pressione **Manter alterações** para mantê-las. Se você não fizer nada, elas são desfeitas automaticamente.
5. **Desfaça.** Abra o **Histórico**. Cada mudança é listada com quem a aprovou e o que aconteceu. Pressione **Desfazer esta alteração** para voltar atrás.

Você pode experimentar os mesmos passos na linha de comando. Este exemplo abre uma porta em um computador que já executa firewalld ou ufw:

```sh
ibexctl plan net.firewall --set allow=8080/tcp
ibexctl apply PLAN_ID
ibexctl history
ibexctl rollback TRANSACTION_ID
```

:::tip
Execute **Verificar agora** novamente depois de uma mudança. A pontuação é atualizada e o achado que você corrigiu desaparece da lista.
:::

Leia [Planos e reversão](/pt-br/concepts/plans-and-rollback/) para ver o quadro completo do que é salvo e do que uma reversão restaura.
