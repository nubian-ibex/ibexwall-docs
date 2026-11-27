---
title: "Desinstalar"
description: "Remova o IbexWall, veja o que é desfeito automaticamente e apague o que ele deixa para trás."
sidebar:
  order: 6
---

Remover o IbexWall desfaz o que o IbexWall mudou e mantém os seus dados até você expurgá-los.

## O que acontece na remoção

Antes que os arquivos sejam removidos, o pacote para de aceitar conexões e executa `ibexwalld --cleanup`. A limpeza:

- reverte todas as mudanças ainda em vigor, da mais recente para a mais antiga, usando o snapshot que cada uma criou: parâmetros do kernel, bloqueios de módulos, drop-ins, unidades, políticas de navegador e regras de firewall;
- remove o que restar da tabela nftables do IbexWall (`table inet ibexwall`);
- nunca toca em uma tabela ou em um arquivo que não sejam do IbexWall.

Depois as unidades são paradas e desativadas.

Uma mudança que não pode ser desfeita é informada e não impede o restante, e a remoção em si não falha. Uma configuração que não pode ser desfeita antes de uma reinicialização (proibir o `kexec` é uma delas) continua em vigor até você reiniciar.

## Remover os pacotes

Remova tudo o que você instalou.

### Fedora

```sh
sudo dnf remove ibexwall ibexwall-desktop ibexwall-mcp ibexwall-selinux
```

### Ubuntu e Debian

```sh
sudo apt remove ibexwall ibexwall-desktop ibexwall-mcp ibexwall-apparmor
```

Os perfis do AppArmor são descarregados e os links deles em `/etc/apparmor.d` são retirados junto com o pacote.

### Arch Linux

```sh
sudo pacman -R ibexwall-desktop ibexwall-mcp ibexwall
```

## O que fica

O estado do IbexWall permanece: o banco de dados e os snapshots, a cadeia de auditoria e as suas configurações em `/etc/ibexwall`. Assim você pode reinstalar e continuar de onde parou.

No Debian e no Ubuntu, o expurgo remove tudo isso:

```sh
sudo apt purge ibexwall ibexwall-desktop ibexwall-mcp ibexwall-apparmor
```

O Fedora e o Arch não têm expurgo. Para apagar os dados, remova você os diretórios, depois que os pacotes tiverem sido removidos:

```sh
sudo rm -rf /var/lib/ibexwall /var/lib/ibexwall-mcp /etc/ibexwall
```

:::caution
Isso apaga definitivamente a cadeia de auditoria e os seus snapshots. Se quiser um registro do que o IbexWall fez, copie `/var/lib/ibexwall` antes.
:::

Os pacotes não tocam na sua pasta pessoal. Se você usou um assistente de IA, o registro das chamadas dele está em `~/.local/state/ibexwall/mcp-audit.jsonl`; apague-o se não quiser mais.

## Conferir que nada sobrou

Depois de uma remoção, a matriz de testes confere que não sobrou nenhuma unidade, processo, arquivo ou parâmetro de kernel do IbexWall. Você pode conferir por conta própria:

```sh
systemctl list-units 'ibexwall*'
sudo nft list tables
```

O segundo comando não deve mostrar `inet ibexwall`.
