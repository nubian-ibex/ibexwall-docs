---
title: "Désinstaller"
description: "Retirez IbexWall, voyez ce qui est annulé automatiquement et supprimez ce qu'il laisse derrière lui."
sidebar:
  order: 6
---

Retirer IbexWall annule ce qu'IbexWall a modifié et conserve vos données jusqu'à ce que vous les purgiez.

## Ce qui se passe à la suppression

Avant la disparition des fichiers, le paquet cesse d'accepter des connexions et exécute `ibexwalld --cleanup`. Le nettoyage :

- annule toutes les modifications encore en vigueur, de la plus récente à la plus ancienne, grâce à l'instantané pris par chacune : réglages du noyau, blocages de modules, fichiers drop-in, unités, politiques de navigateur et règles de pare-feu ;
- supprime ce qui reste de la table nftables d'IbexWall (`table inet ibexwall`) ;
- ne touche jamais à une table ou à un fichier qui n'appartient pas à IbexWall.

Les unités sont ensuite arrêtées et désactivées.

Une modification qui ne peut pas être annulée est signalée et n'arrête pas le reste, et la suppression elle-même n'échoue pas. Un réglage qui ne peut pas être annulé avant un redémarrage (l'interdiction de `kexec` en est un) reste en vigueur jusqu'au redémarrage.

## Retirer les paquets

Retirez tout ce que vous avez installé.

### Fedora

```sh
sudo dnf remove ibexwall ibexwall-desktop ibexwall-mcp ibexwall-selinux
```

### Ubuntu et Debian

```sh
sudo apt remove ibexwall ibexwall-desktop ibexwall-mcp ibexwall-apparmor
```

Les profils AppArmor sont déchargés et leurs liens dans `/etc/apparmor.d` sont retirés avec le paquet.

### Arch Linux

```sh
sudo pacman -R ibexwall-desktop ibexwall-mcp ibexwall
```

## Ce qui reste

L'état d'IbexWall est conservé : sa base de données et ses instantanés, la chaîne d'audit et vos réglages dans `/etc/ibexwall`. Vous pouvez ainsi réinstaller et reprendre là où vous en étiez.

Sur Debian et Ubuntu, la purge les supprime :

```sh
sudo apt purge ibexwall ibexwall-desktop ibexwall-mcp ibexwall-apparmor
```

Fedora et Arch n'ont pas de purge. Pour effacer les données, supprimez vous-même les répertoires, une fois les paquets retirés :

```sh
sudo rm -rf /var/lib/ibexwall /var/lib/ibexwall-mcp /etc/ibexwall
```

:::caution
Cette commande efface définitivement la chaîne d'audit et vos instantanés. Si vous voulez garder une trace de ce qu'IbexWall a fait, copiez d'abord `/var/lib/ibexwall`.
:::

Les paquets ne touchent pas à votre dossier personnel. Si vous avez utilisé un assistant IA, le journal de ses appels se trouve dans `~/.local/state/ibexwall/mcp-audit.jsonl` ; supprimez-le si vous n'en voulez plus.

## Vérifier qu'il ne reste rien

Après une suppression, la matrice de tests vérifie qu'aucune unité, aucun processus, fichier ou réglage du noyau d'IbexWall ne subsiste. Vous pouvez le vérifier vous-même :

```sh
systemctl list-units 'ibexwall*'
sudo nft list tables
```

La seconde commande ne doit pas afficher `inet ibexwall`.
