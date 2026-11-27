---
title: "Vie privée"
description: "IbexWall n'a pas de télémétrie ; cette page dit ce qu'il conserve, où, et comment le vérifier."
sidebar:
  order: 3
---

IbexWall n'envoie rien sur vous, nulle part. Pas de comptes, pas de statistiques d'usage, pas d'appels vers un serveur. Quelque chose ne quitte la machine que quand vous le demandez, par exemple une requête DNS que vous faites ou une mise à jour de paquets que vous lancez.

## Ce que conserve le résolveur

Quand vous activez le DNS sécurisé, le résolveur voit chaque nom que votre ordinateur interroge. Il n'écrit pas ces noms. Il ne conserve que des compteurs : domaines bloqués par la liste, tentatives d'accès à d'autres serveurs DoH, requêtes transmises chiffrées et échecs en amont. L'écran DNS sécurisé les affiche sous « Depuis le démarrage du résolveur » et indique « Uniquement des compteurs. IbexWall n'enregistre pas les domaines que vous consultez. »

Le code est testé sur ce point : un test vérifie que le traitement des requêtes ne journalise aucun nom.

## Ce que conserve le moniteur de connexions

Applications et réseau enregistre quel programme s'est connecté où, et combien de fois. Il conserve des nombres et des heures, jamais ce qui a été envoyé. Tout ce qui est affiché reste sur cet ordinateur.

## Ce que voit un assistant IA

Un assistant que vous connectez ne voit que ce que ses portées autorisent. Les noms, les adresses, les noms de réseaux et les dossiers personnels sont remplacés par des pseudonymes stables avant que la réponse quitte IbexWall, et les plugins sensibles (le plugin VPN, par exemple) sont fermés aux assistants par défaut. Voir [Connecter une IA](/fr/guides/connect-an-ai/).

## Où se trouvent les données

- `/var/lib/ibexwall` : l'état d'IbexWall, dont sa base de données, les instantanés et la chaîne d'audit.
- `/etc/ibexwall` : vos réglages, comme la configuration du DNS sécurisé, les réglages du pare-feu et `mcp.toml`.
- `/run/ibexwall` : le socket de contrôle, recréé à chaque démarrage.
- `/var/lib/ibexwall-mcp` : le répertoire propre au serveur MCP.
- `~/.local/state/ibexwall/mcp-audit.jsonl` : le journal de ce qu'a fait le client d'un assistant, dans votre dossier personnel.

La désinstallation conserve tout cela jusqu'à ce que vous purgiez. Voir [Désinstaller](/fr/guides/uninstall/).

## Ce qui traverse le réseau

Uniquement ce que vous avez choisi d'activer :

- Les requêtes DNS chiffrées vers le fournisseur choisi, par TLS, HTTPS ou QUIC.
- Les téléchargements de listes de blocage du DNS sécurisé, en HTTPS uniquement.
- Les requêtes au gestionnaire de paquets faites par certains plugins, par exemple la vérification des mises à jour. Le plugin des vulnérabilités connues fonctionne hors ligne à partir du cache du gestionnaire de paquets lui-même.
- Les connexions que vous ouvrez vers le serveur MCP, si vous activez l'accès à distance. Il ne parle qu'en TLS.

La règle derrière tout cela : rien ne quitte la machine en clair. Une vérification à la compilation échoue sur une adresse `http://` en clair dans le code de production, ainsi que sur tout service à l'écoute sur le réseau au-delà des deux connus : le résolveur sur l'adresse de boucle locale `127.0.0.153` et le serveur MCP.

## Comment vérifier par vous-même

Vous n'avez pas à nous croire sur parole.

- Le code source se trouve sur [github.com/nubian-ibex/ibexwall](https://github.com/nubian-ibex/ibexwall). Le garde-fou qui fait échouer la compilation est `xtask/src/egress.rs`.
- Regardez à quoi votre ordinateur se connecte. L'écran **Applications et réseau** liste les connexions par programme, et vos propres outils (un journal de pare-feu, ou `ss -tp`) montrent le reste.
- Exécutez `ibexctl audit verify` pour confirmer que la chaîne d'audit est intacte.
- Lisez les autorisations d'un plugin dans **Plugins**. Aucun des plugins officiels n'a accès au réseau.

:::note
Ce qu'un modèle d'IA connecté fait des réponses qu'il reçoit échappe à IbexWall. Préférez un modèle local pour tout ce qui dépasse l'état du système.
:::
