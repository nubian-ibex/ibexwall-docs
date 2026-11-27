---
title: "Questions fréquentes"
description: "Réponses courtes sur ce que fait IbexWall, ce qu'il conserve et comment il se comporte."
sidebar:
  order: 20
---

## IbexWall envoie-t-il des données quelque part ?

Non. Pas de télémétrie, pas de compte, pas de statistiques d'usage. Quelque chose ne quitte la machine que si vous le demandez, comme une requête DNS chiffrée ou le téléchargement d'une liste de blocage. Voir [Vie privée](/fr/concepts/privacy/).

## Peut-il casser mon système ?

Tout réglage de sécurité peut casser quelque chose, et IbexWall dit quoi avant que vous appliquiez. Chaque modification prend d'abord un instantané et peut être annulée depuis l'Historique. Les modifications qui pourraient couper votre réseau s'annulent d'elles-mêmes si vous ne les confirmez pas. Voir [Plans et annulation](/fr/concepts/plans-and-rollback/).

## Remplace-t-il mon pare-feu ?

Non. Quand firewalld ou ufw est en cours d'exécution, IbexWall demande à cet outil d'effectuer la modification. En l'absence des deux, il peut proposer une protection de base dans sa propre table nftables. Il ne modifie jamais les fichiers de votre distribution ni les tables d'un autre programme.

## Ai-je besoin de la ligne de commande ?

Non. La fenêtre fait tout. `ibexctl` est là pour les personnes qui préfèrent un terminal ou veulent des scripts.

## Quelles distributions fonctionnent ?

Fedora, Ubuntu 24.04 et 26.04, Debian et Arch Linux. Voir [Installer](/fr/getting-started/install/).

## Que signifie le score ?

C'est un nombre sur 100 : le poids des vérifications en ordre, divisé par le poids des vérifications qui s'appliquent à votre ordinateur. Les vérifications qui ne peuvent pas être évaluées ne comptent ni pour ni contre. Voir [Premier lancement](/fr/getting-started/first-run/).

## Pourquoi mon score affiche-t-il des vérifications non évaluées ?

Soit le plugin d'une vérification est désactivé, soit votre système ne donne pas l'information à IbexWall. Activer plus de plugins permet d'en évaluer davantage. Voir [Plugins](/fr/concepts/plugins/).

## Est-il sûr de laisser un assistant IA se connecter ?

Un assistant peut lire votre état et, si vous le permettez, suggérer des modifications. Il ne peut rien appliquer, approuver ni annuler, et vous approuvez le plan lui-même, pas les mots de l'assistant. Ce que les portées autorisent part tout de même vers le modèle que vous avez connecté. Voir [Connecter une IA](/fr/guides/connect-an-ai/).

## Que se passe-t-il si le démon plante ?

Le réseau continue de fonctionner, car IbexWall laisse passer en cas d'échec. Au démarrage suivant, une modification en cours d'application est annulée.

## Me protège-t-il d'un attaquant qui a les droits root ?

Non. Un attaquant disposant des droits root peut désactiver IbexWall. Voir le [Modèle de sécurité](/fr/concepts/security-model/).

## Quelles langues l'application parle-t-elle ?

Anglais, portugais (Brésil), espagnol, français et allemand. Elle suit la langue de votre système sauf si vous en choisissez une dans les Réglages. Voir [Traduire](/fr/contributing/translating/) pour en ajouter une.

## Fonctionne-t-il hors ligne ?

Les vérifications, oui. Le DNS sécurisé, les mises à jour des listes de blocage et tout ce qui communique avec l'extérieur demandent une connexion, et le plugin des vulnérabilités connues fonctionne à partir du cache du gestionnaire de paquets lui-même.

## Mes modifications survivent-elles à une mise à niveau ?

Oui. Les modifications déjà faites, votre Historique et votre pare-feu sont conservés. Voir [Installer](/fr/getting-started/install/).

## Que deviennent mes données si je désinstalle ?

Elles restent jusqu'à ce que vous les purgiez. Voir [Désinstaller](/fr/guides/uninstall/).

## Est-il gratuit ?

Oui. IbexWall est un logiciel libre et open source sous licence GPL-3.0-or-later. Le code se trouve sur [github.com/nubian-ibex/ibexwall](https://github.com/nubian-ibex/ibexwall).
