---
title: "Premier lancement"
description: "Ouvrez IbexWall, lisez le score et faites votre première modification en toute sécurité."
sidebar:
  order: 2
---

## Ouvrir l'application

Lancez **IbexWall** depuis le menu des applications. La fenêtre affiche une barre latérale avec Vue d'ensemble, Plugins, État du système, Historique et Réglages, ainsi que les écrans DNS sécurisé, Applications et réseau, Pare-feu, Durcissement, l'assistant IA et Connecter une IA. La ligne au bas de la barre latérale reste visible et vous indique l'état du service : « Protection active » quand l'état du système est bon, « Service en cours d'exécution » quand ce n'est pas encore le cas, et ainsi de suite jusqu'à « Le service ne répond pas ».

Au premier lancement, un court message de bienvenue explique le fonctionnement de la demande de mot de passe, effectue une première vérification, propose d'activer les protections recommandées avec un seul mot de passe, liste les programmes dont certaines protections ont encore besoin (avec la commande pour les installer) et mentionne ce qui change sur un ordinateur géré par votre organisation. Les Réglages permettent de le réafficher.

Si la fenêtre indique qu'elle ne peut pas joindre le service IbexWall, rien n'est perdu : vos protections continuent de fonctionner, la fenêtre ne peut simplement pas lire leur état. Voir [Dépannage](/fr/guides/troubleshooting/).

## Le score

La Vue d'ensemble affiche « Vérifions votre ordinateur » tant qu'aucune vérification n'a eu lieu. Appuyez sur **Vérifier maintenant**. La vérification ne fait que lire votre système et ne modifie rien.

Le score est un nombre sur 100. Chaque vérification a un poids qui dépend de sa gravité (Info, Faible, Moyenne, Élevée ou Critique). Le score est la somme des poids des vérifications en ordre, divisée par les poids des vérifications qui s'appliquent à cet ordinateur.

Sous le score, des cartes regroupent les résultats : Démarrage sécurisé, Disque chiffré, Pare-feu, Limites des programmes, Accès administrateur, Exposition réseau, et Mises à jour et micrologiciels.

## Non évalué

Une vérification peut être **Pas encore évalué** ou **Sans objet ici**. Le premier état signifie qu'IbexWall ne peut pas encore la juger, par exemple parce que le plugin qui la fournit est désactivé ou que le système ne donne pas l'information. Le second signifie que la vérification n'a pas de sens sur cet ordinateur.

Aucun des deux ne compte pour ou contre votre score. La Vue d'ensemble vous indique combien de vérifications ne peuvent pas être évaluées. Vous pouvez activer d'autres plugins pour en évaluer davantage ; voir [Plugins](/fr/concepts/plugins/).

## État du système

Ouvrez **État du système** pour voir chaque vérification, ce qu'elle signifie et ce qu'elle vaut. Chaque vérification affiche son statut (En ordre, Attention, Sans objet ici ou Pas encore évalué), sa gravité, et une recommandation quand quelque chose demande votre attention. La même page explique comment le score est calculé.

## Faire votre première modification

Choisissez une petite recommandation à faible risque. À titre d'exemple, prenez un réglage dans [Durcissement](/fr/guides/hardening/).

1. **Choisir.** Cochez les réglages voulus, ou choisissez la modification sur son écran. Une barre au bas de la fenêtre indique combien de modifications sont prêtes, par exemple « 3 modifications prêtes ». Rien n'a encore changé.
2. **Vérifier.** Appuyez sur **Vérifier et appliquer**. Un panneau s'ouvre à droite avec trois étapes numérotées : Vérifier, Appliquer et Conserver. Vérifier liste exactement les fichiers, unités ou règles de pare-feu que la modification touche, l'aperçu des différences et « Ce que cela peut affecter ». Un point de restauration est créé avant toute modification. Appuyez sur **Fermer** pour sortir sans rien changer.
3. **Appliquer.** Appuyez sur **Appliquer**. Le système demande votre mot de passe via la fenêtre habituelle du bureau, car l'application demande un administrateur.
4. **Conserver.** Si la modification peut affecter votre réseau, le panneau lance un compte à rebours. Appuyez sur **Conserver les modifications** pour les garder. Si vous ne faites rien, elles sont annulées automatiquement.
5. **Annuler.** Ouvrez l'**Historique**. Chaque modification y figure avec la personne qui l'a approuvée et ce qui s'est passé. Appuyez sur **Annuler cette modification** pour revenir en arrière.

Vous pouvez essayer les mêmes étapes en ligne de commande. Cet exemple ouvre un port sur un ordinateur qui exécute déjà firewalld ou ufw :

```sh
ibexctl plan net.firewall --set allow=8080/tcp
ibexctl apply PLAN_ID
ibexctl history
ibexctl rollback TRANSACTION_ID
```

:::tip
Relancez **Vérifier maintenant** après une modification. Le score se met à jour et le constat que vous avez corrigé disparaît de la liste.
:::

Lisez [Plans et annulation](/fr/concepts/plans-and-rollback/) pour comprendre en détail ce qui est enregistré et ce qu'une annulation restaure.
