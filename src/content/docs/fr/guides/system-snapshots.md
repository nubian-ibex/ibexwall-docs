---
title: "Instantanés système"
description: "Faites prendre à snapper un instantané du système autour des modifications à risque."
sidebar:
  order: 9
---

:::note
Disponible depuis la 0.6.0.
:::

IbexWall peut annuler ses propres modifications, mais cela suppose une machine qui démarre encore. Si vous utilisez [snapper](http://snapper.io/), IbexWall peut lui demander un instantané du système avant une modification à risque, puis un autre après. Cette option est désactivée tant que vous ne l'activez pas.

## Ce qu'il vous faut

- snapper installé, avec une configuration nommée `root` qui couvre `/`. Il faut généralement un système de fichiers racine Btrfs ou LVM thin.
- IbexWall ne configure pas snapper. Suivez le guide de votre distribution, par exemple `snapper -c root create-config /` sur un système Btrfs adapté.

## L'activer

Dans l'application, ouvrez les **Réglages** et utilisez **Instantanés système**. Là où il est impossible de prendre des instantanés, l'écran en explique la raison et l'interrupteur reste désactivé. En ligne de commande :

```sh
ibexctl snapshots status
ibexctl snapshots on
```

## Quelles modifications

Les modifications marquées comme risquées : celles qui touchent au réseau, à la connexion ou au démarrage, et celles qui demandent un redémarrage pour être annulées. La vérification indique qu'un instantané est pris d'abord. Les autres modifications ne donnent lieu à aucun instantané. Quand une vérification contient plusieurs modifications, celles qui prennent un instantané sont appliquées en premier, pour que l'instantané précède toutes les autres.

## Ce qui se passe

1. IbexWall enregistre son [fichier de réglages](/fr/guides/settings-file/) dans `/etc/ibexwall/state-export.json`, pour que l'instantané contienne ce que vous aviez choisi.
2. snapper prend le premier instantané. **S'il échoue, rien n'est modifié** et la raison est affichée.
3. La modification est appliquée.
4. snapper prend le second instantané, lié au premier. Si celui-ci échoue, la modification reste en place et vous en êtes informé.

L'**Historique** affiche les numéros des instantanés. Les deux utilisent le nettoyage `number` de snapper : vos limites snapper décident donc de leur durée de conservation, et `snapper list` les montre avec la transaction IbexWall dans leurs données utilisateur.

Si snapper cesse de fonctionner et que vous devez appliquer une modification, désactivez les instantanés système.

## Restaurer

IbexWall ne restaure ni ne supprime jamais un instantané : utilisez snapper, en suivant sa documentation et celle de votre distribution. Une restauration affecte tout ce que contient l'instantané, pas seulement ce qu'IbexWall a modifié. Pour annuler uniquement les modifications d'IbexWall, utilisez l'**Historique** ou un [point de restauration](/fr/concepts/plans-and-rollback/).

## Timeshift

IbexWall ne pilote pas Timeshift. Si vous l'utilisez, prenez un instantané à la main avant une modification dont vous n'êtes pas sûr.
