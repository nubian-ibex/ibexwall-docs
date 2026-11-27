---
title: "Documentation d'IbexWall"
description: "Comment installer, utiliser et comprendre IbexWall, un centre de sécurité gratuit pour les bureaux Linux."
sidebar:
  order: 1
---

IbexWall est un centre de sécurité libre et open source (GPL-3.0-or-later) pour les bureaux Linux. Il montre à quel point votre ordinateur est sûr avec un score sur 100 et une liste de vérifications, explique en termes simples quoi corriger, et le corrige avec des modifications que vous vérifiez d'abord et pouvez annuler.

Rien n'est modifié sans un plan que vous pouvez lire. Chaque modification prend un instantané avant d'être appliquée, et vous pouvez l'annuler depuis l'Historique. IbexWall n'a ni télémétrie, ni comptes, ni statistiques d'usage.

:::note
La version 1.0 est en préparation et il n'y a pas encore de version publique. Ces pages décrivent le fonctionnement prévu de la version 1.0. Les paquets seront publiés avec chaque version sur la [page des versions GitHub](https://github.com/nubian-ibex/ibexwall/releases).
:::

## À qui s'adressent ces pages

Les guides sont écrits pour les personnes qui utilisent un bureau Linux et veulent le protéger, qu'elles connaissent ou non la ligne de commande. Les pages de concepts expliquent comment IbexWall effectue des modifications et pourquoi il est construit ainsi, pour les lecteurs qui veulent savoir ce qui s'exécute en root sur leur machine. Les pages de contribution s'adressent aux personnes qui veulent traduire ou améliorer IbexWall.

IbexWall fonctionne sur Fedora, Ubuntu 24.04 et 26.04, Debian et Arch Linux. Chacune a été testée dans des machines virtuelles.

## Par où continuer

### Pour commencer

- [Installer IbexWall](/fr/getting-started/install/) : les paquets, leur installation sur chaque distribution, la mise à niveau.
- [Premier lancement](/fr/getting-started/first-run/) : le score, l'écran Vue d'ensemble et votre première modification.

### Concepts

- [Plans et annulation](/fr/concepts/plans-and-rollback/) : comment une modification est planifiée, appliquée, confirmée et annulée.
- [Plugins](/fr/concepts/plugins/) : ce qu'est chaque protection et ce qu'elle a le droit de faire.
- [Vie privée](/fr/concepts/privacy/) : ce qu'IbexWall conserve, où, et comment le vérifier.
- [Modèle de sécurité](/fr/concepts/security-model/) : qui peut faire quoi, et ce contre quoi IbexWall ne protège pas.

### Guides

- [Durcissement](/fr/guides/hardening/) : 26 réglages du noyau, du réseau, du système de fichiers et des modules.
- [Pare-feu et applications](/fr/guides/firewall-and-apps/) : qui peut joindre cet ordinateur et quels programmes peuvent accéder au réseau.
- [DNS sécurisé](/fr/guides/secure-dns/) : requêtes chiffrées, blocage et DNS partagé.
- [Connecter une IA](/fr/guides/connect-an-ai/) : laisser un assistant lire votre état et suggérer des modifications.
- [La ligne de commande](/fr/guides/command-line/) : `ibexctl` par tâche.
- [Dépannage](/fr/guides/troubleshooting/) : quand quelque chose ne fonctionne pas.
- [Désinstaller](/fr/guides/uninstall/) : ce qui est annulé et ce qui reste.

### Plus

- [Questions fréquentes](/fr/faq/)
- [Contribuer](/fr/contributing/) : compiler, tester et envoyer des modifications.
- [Traduire](/fr/contributing/translating/) : ajouter ou améliorer une langue.

Le code source se trouve sur [github.com/nubian-ibex/ibexwall](https://github.com/nubian-ibex/ibexwall) et le site du projet est [ibexwall.com](https://ibexwall.com).
