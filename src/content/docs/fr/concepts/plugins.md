---
title: "Plugins"
description: "Ce qu'est un plugin, ce que couvrent les 32 plugins officiels et ce qu'un plugin est autorisé à faire."
sidebar:
  order: 2
---

Chaque protection d'IbexWall est un plugin. Un plugin lit une partie de votre système, signale des constats et, quand il peut corriger quelque chose, décrit la modification. Il n'applique jamais la modification lui-même : c'est le cœur qui le fait, selon le même processus de [plan, instantané, approbation et annulation](/fr/concepts/plans-and-rollback/) que tout le reste.

## Types

- **Vérification** (affiché « Lecture seule ») : lit le système et signale. Elle ne peut rien modifier.
- **Contrôle** (affiché « Modifie le système ») : propose aussi des modifications, comme une règle de pare-feu ou un réglage du noyau. Un plugin de contrôle est toujours aussi une vérification.

Chaque plugin a aussi une origine, indiquée sur sa carte : Officiel, Communauté ou Local.

## Les 32 plugins officiels

La liste complète, avec ce que chacun lit et modifie, se trouve dans le [catalogue des plugins](/fr/reference/plugins/). Par domaine :

- **Réseau :** DNS sécurisé (`net.dns`), Pare-feu (`net.firewall`), Ports ouverts, vus avec nmap (`net.exposure`), Heure sécurisée (NTS) (`net.nts`), VPN et kill switch (`net.vpn`), Confidentialité du Wi-Fi (`net.wifi`).
- **Applications :** Accès réseau Flatpak (`apps.flatpak-network`), Permissions Flatpak (`apps.flatpak-perms`).
- **Durcissement du système :** Durcissement (`system.hardening`), Durcissement du noyau (`system.sysctl`), Modules du noyau (`system.modules`), Montages temporaires (`system.mounts`), Vidages mémoire (core dumps) (`system.coredump`).
- **État du système :** État du système (`system.posture`), Ports exposés (`system.ports`), Comptes (`system.accounts`), Serveur SSH (`system.ssh`), Verrouillage de l'écran (`system.session-lock`), Micrologiciels (`system.firmware`), Mises à jour automatiques (`system.updates`).
- **Audits et assistants :** Audit de sécurité avec Lynis (`system.audit`), Vérification du profil de sécurité avec OpenSCAP (`system.openscap`), Assistants IA (`system.assistant`).
- **Poste de travail :** Antimalware (`endpoint.av`), Intégrité des fichiers (`endpoint.integrity`), Mode d'urgence (`endpoint.isolate`), Persistance (`endpoint.persistence`), Analyse de rootkits (`endpoint.rootkit`).
- **Périphériques et vie privée :** Protection USB (`device.usb`), Caméra et microphone (`privacy.camera-mic`), Télémétrie (`privacy.telemetry`).
- **Vulnérabilités :** Vulnérabilités connues (`vuln.cves`).

Certains plugins utilisent des outils externes que vous installez vous-même : ClamAV et YARA, rkhunter et chkrootkit, nmap, Lynis, OpenSCAP, USBGuard, chrony. IbexWall ne les inclut pas.

## Activer ou désactiver un plugin

Ouvrez **Plugins**. Chaque plugin affiche Activé ou Désactivé, et un panneau de détails liste ses constats ouverts et ce qu'il peut faire. Certains plugins sont activés au départ, comme État du système, Durcissement et Durcissement du noyau. D'autres sont désactivés au départ, comme DNS sécurisé, Pare-feu et Antimalware, parce qu'ils modifient des choses ou lancent des analyses.

En ligne de commande :

```sh
ibexctl plugins list
ibexctl plugins info net.dns
ibexctl plugins enable net.dns
ibexctl plugins disable net.dns
```

L'activation et la désactivation demandent un mot de passe administrateur. Un plugin que le système ne peut pas utiliser affiche « Non compatible avec ce système », et un plugin contrôlé par une politique d'organisation affiche « Défini par votre organisation ».

## Ce que signifient les autorisations

Chaque plugin déclare dans un manifeste ce qu'il peut faire. Le panneau de détails le présente en phrases simples :

- **Lire le système ; il ne peut rien modifier :** le plugin n'a aucun droit d'écriture.
- **Modifier des fichiers dans ... :** les dossiers où il peut écrire, comme `/etc/ibexwall/dns`.
- **Contrôler des services :** les unités systemd qu'il peut démarrer, arrêter ou redémarrer.
- **Définir des paramètres du noyau :** les clés sysctl qu'il peut définir.
- **Exécuter des programmes :** les commandes fixes qu'il peut exécuter, sans shell.
- **Ajouter des règles de pare-feu avec son propre préfixe :** des règles de la table d'IbexWall dont les noms commencent par le préfixe du plugin.

Le cœur vérifie chaque modification proposée par rapport à cette déclaration au moment du plan, puis à nouveau à l'application. Toute opération qui en sort est refusée.

## Bac à sable et signatures

Les plugins officiels sont un seul programme signé que systemd lance une fois par plugin. Chacun s'exécute dans sa propre unité isolée : un utilisateur dynamique, un système en lecture seule, uniquement les capacités listées dans son manifeste, et aucun réseau sauf déclaration. Sous AppArmor ou SELinux, les plugins sont encore plus confinés.

Chaque manifeste est signé. Le démon est compilé avec la clé publique de la version et refuse un manifeste qui ne se vérifie pas : un paquet installé exécute donc exactement les plugins qu'il a livrés. Un plugin local que vous ajoutez vous-même n'est approuvé que par une étape explicite et porte l'étiquette Local.
