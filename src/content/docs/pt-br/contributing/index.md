---
title: "Contribuir"
description: "Como compilar, testar e enviar mudanças ao IbexWall."
sidebar:
  order: 1
---

O IbexWall roda como root nos computadores das pessoas, então as mudanças seguem um padrão exigente: segurança e a capacidade de desfazer vêm antes de recursos e velocidade. Esta página cobre o lado prático. O código está em [github.com/nubian-ibex/ibexwall](https://github.com/nubian-ibex/ibexwall). Para adicionar um idioma, veja [Traduzir](/pt-br/contributing/translating/).

## O host nunca é alterado

Esta é a primeira regra. No desenvolvimento, nunca aplique nftables, sysctl, configurações de DNS, unidades do systemd ou eBPF na sua própria máquina, e não use `sudo` em scripts. O comportamento do sistema é testado de duas formas seguras:

- em máquinas virtuais, com `cargo xtask vm-test`;
- com `IBEXWALL_ROOT`, que aponta o IbexWall para um diretório em vez de `/`, junto com as implementações falsas do sistema em `ibexwall-sys`.

Os artefatos próprios do IbexWall são as únicas coisas que ele escreve: `table inet ibexwall` e arquivos com `ibexwall` no nome. Os plugins propõem e o núcleo executa, então um novo efeito no sistema precisa de uma operação tipada, de uma declaração no manifesto do plugin, de uma operação inversa e de testes. Nada de chamadas ao shell.

## Preparação

- Rust com a toolchain fixada em `rust-toolchain.toml`.
- `cargo install cargo-nextest cargo-deny`.
- `pnpm` para a interface em `ui/`.
- Para os testes em VM: `qemu-system-x86_64`, `qemu-img`, `genisoimage`, `curl` e `/dev/kvm`.

## Compilar e testar

```sh
cargo fmt --all
cargo clippy --workspace --all-targets -- -D warnings
cargo nextest run --workspace
cargo deny check
cargo xtask schemas --check
```

Se você mudar um tipo em `ibexwall-proto`, execute `cargo xtask schemas` e faça commit do `spec/` regenerado no mesmo commit.

Para a interface:

```sh
pnpm -C ui test
pnpm -C ui lint
pnpm -C ui e2e
```

## Experimentar o aplicativo sem tocar no seu sistema

`scripts/dev-sandbox.sh` abre o aplicativo de desktop contra um daemon isolado que usa `IBEXWALL_ROOT`, então nenhuma política do polkit, unidade ou regra nftables é instalada na sua máquina. Compile antes o frontend e os binários; o comentário no início do script lista os comandos. O daemon do ambiente isolado autoriza apenas o usuário atual e é encerrado, junto com seus plugins, quando a janela é fechada.

## A matriz de VMs

As máquinas virtuais rodam o de verdade: systemd, polkit e ativação por socket.

```sh
cargo xtask vm-test --distro fedora --phase f1
```

As distribuições são `fedora`, `ubuntu-24.04`, `ubuntu-26.04`, `debian` e `arch`. As imagens são as imagens de nuvem oficiais, conferidas com suas somas de verificação e armazenadas em cache em `~/.cache/ibexwall/vm/`. A fase de empacotamento, `--phase f10`, compila os pacotes, instala-os, faz mudanças reais, atualiza, remove e confere que nada fica para trás.

## Commits e assinatura DCO

- Use Conventional Commits (`feat:`, `fix:`, `docs:`, `ci:`), com o assunto no modo imperativo.
- Todo commit precisa de uma assinatura DCO: `git commit -s`. O trailer precisa coincidir com o autor do commit. Não há CLA.
- Uma mudança lógica por commit. Mantenha refatorações separadas de mudanças de comportamento.
- Os testes acompanham a mudança: testes de unidade para a lógica, testes em VM ou com implementações falsas para tudo o que toca o sistema, e testes de caos para rede ou DNS.
- Toda string de interface é entregue com o texto em inglês e em português (Brasil) no mesmo commit.
- Novas dependências precisam de uma justificativa, e as licenças delas precisam estar de acordo com o `deny.toml`.

## Relatar um problema de segurança

Não abra uma issue pública. Use os [GitHub Security Advisories](https://github.com/nubian-ibex/ibexwall/security/advisories/new).
