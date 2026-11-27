---
title: "La ligne de commande"
description: "Utilisez ibexctl pour vérifier, planifier, appliquer et annuler des modifications depuis un terminal."
sidebar:
  order: 5
---

`ibexctl` est la ligne de commande d'IbexWall. Elle fait ce que fait la fenêtre, via le même démon et les mêmes contrôles polkit : une modification demande donc toujours un plan et l'approbation d'un administrateur. Elle est fournie avec le paquet `ibexwall`.

Ajoutez `--json` à n'importe quelle commande pour une sortie lisible par une machine :

```sh
ibexctl --json status
```

## État et vérifications

```sh
ibexctl status
ibexctl check
ibexctl check system.posture
ibexctl findings
ibexctl findings --plugin net.dns
```

`status` affiche la version du démon, la distribution, le noyau et si quelque chose est dégradé. `check` exécute les vérifications de tous les plugins activés, ou d'un seul, et liste les constats. `findings` liste ce qui a été trouvé la dernière fois sans rien exécuter.

## Plugins

```sh
ibexctl plugins list
ibexctl plugins info system.hardening
ibexctl plugins enable net.dns
ibexctl plugins disable net.dns
```

Voir [Plugins](/fr/concepts/plugins/) pour les identifiants.

## Planifier, appliquer, confirmer, annuler

```sh
ibexctl plan net.firewall --set allow=8080/tcp
ibexctl apply PLAN_ID
ibexctl apply PLAN_ID --confirm-timeout 90
ibexctl confirm TRANSACTION_ID
ibexctl history
ibexctl rollback TRANSACTION_ID
```

`plan` construit un aperçu et affiche un identifiant de plan ; `--set KEY=VALUE` transmet un réglage au plugin, et `--set-file KEY=PATH` lit un réglage dans un fichier texte (jusqu'à 64 Kio). Quand une modification risque de couper le réseau, `apply` se termine par « applied; awaiting confirmation » et sort avec le code 5 : exécutez `ibexctl confirm` pour la conserver, ou attendez qu'elle soit annulée. Voir [Plans et annulation](/fr/concepts/plans-and-rollback/).

```sh
ibexctl audit verify
ibexctl events
ibexctl events --follow
```

`audit verify` vérifie la chaîne d'audit. `events` affiche les événements récents, et `--follow` diffuse les nouveaux au fil de l'eau.

## Pare-feu et applications

```sh
ibexctl firewall status
ibexctl firewall allow service:http --yes
ibexctl firewall deny 8080/tcp
ibexctl firewall profile travel
ibexctl apps list
ibexctl apps info APP_KEY
ibexctl apps default ask
ibexctl apps set APP_KEY block
ibexctl prompts list
ibexctl prompts answer ID allow --scope always
```

Les commandes du pare-feu affichent le plan, sauf si vous ajoutez `--yes`. Les profils nécessitent firewalld. Voir [Pare-feu et applications](/fr/guides/firewall-and-apps/).

## Assistants

```sh
ibexctl mcp config claude-code --with-proposals
ibexctl mcp token --name "work laptop" --preset plan --expires 2027-01-31
ibexctl proposals list --status pending
ibexctl proposals show ID
ibexctl proposals approve ID
ibexctl proposals reject ID
```

`mcp config` accepte `claude-code`, `opencode` ou `vscode`. Voir [Connecter une IA](/fr/guides/connect-an-ai/).

## Codes de sortie

- `0` : terminé.
- `1` : une erreur. Si le démon est injoignable, le message nomme le socket.
- `2` : mauvaise utilisation.
- `3` : permission refusée.
- `4` : verrouillé par une politique d'organisation.
- `5` : appliqué, en attente de votre confirmation.
- `10` : `check` a trouvé quelque chose.

Le code 10 permet d'utiliser `ibexctl check` dans un script qui doit échouer quand une vérification échoue.

## L'interface en terminal

```sh
ibexctl tui
```

Cette commande ouvre une interface interactive dans le terminal. Elle dialogue avec le même démon, elle fonctionne donc via SSH ou sans environnement de bureau.
