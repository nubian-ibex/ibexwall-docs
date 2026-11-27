---
title: "Plans et annulation"
description: "Comment IbexWall planifie, applique, confirme et annule chaque modification."
sidebar:
  order: 1
---

Chaque modification faite par IbexWall passe par les mêmes étapes. C'est ce qui vous permet d'essayer un réglage sans craindre d'y rester coincé.

## Points de restauration

Un point de restauration est un nom que vous donnez à l'état actuel : tout ce qu'IbexWall modifie ensuite peut être annulé d'un seul coup, du plus récent au plus ancien. Créez-en un avant d'essayer quelque chose d'important, avec `ibexctl restore-point create NAME`, et revenez-y avec `ibexctl restore-point go NAME` (l'application propose la même carte dans l'Historique). Le retour affiche les modifications qu'il va annuler avant de le faire, et un échec en cours de route s'arrête en nommant la modification, le reste pouvant être retenté.

## Les étapes

1. **Plan.** Un plugin décrit une modification, et le cœur la transforme en plan : les fichiers, unités systemd, réglages du noyau ou règles de pare-feu exacts, un aperçu des différences et ce qui pourrait casser. Un plan ne change rien. En ligne de commande, c'est `ibexctl plan`, et l'application le présente comme la première étape, Vérifier, du panneau de vérification.
2. **Instantané.** Avant d'appliquer, le cœur enregistre ce que la modification va toucher. Les écrans appellent cela un point de restauration.
3. **Approbation.** Vous approuvez le plan. L'application demande les droits d'administrateur, le bureau demande donc votre mot de passe.
4. **Application.** Seul le cœur, le démon qui s'exécute en root, applique la modification. Les plugins ne le font jamais.
5. **Confirmation.** Certaines modifications pourraient couper votre réseau, comme une règle de pare-feu, le DNS sécurisé ou le mode d'urgence. Pour celles-là, IbexWall attend votre confirmation. Le délai par défaut est de 60 secondes, et l'écran affiche les secondes restantes. Si vous ne confirmez pas, la modification s'annule toute seule.

En ligne de commande, une modification en attente de confirmation sort avec le code 5 et affiche la commande pour la conserver :

```sh
ibexctl confirm TRANSACTION_ID
```

Vous pouvez choisir un autre délai avec `ibexctl apply PLAN_ID --confirm-timeout SECONDS`.

## Historique

L'**Historique** liste chaque modification, la personne qui l'a approuvée et son résultat :

- Appliquée et conservée.
- Annulée.
- En attente de confirmation.
- Échec (annulée).

Chaque entrée a un bouton **Annuler cette modification**. En ligne de commande, `ibexctl history` liste les transactions et `ibexctl rollback TRANSACTION_ID` en annule une.

## Ce qu'une annulation restaure

Une annulation remet ce que contenait l'instantané, c'est-à-dire ce que cette modification a touché : fichiers et drop-ins, unités, réglages du noyau, blocages de modules, politiques de navigateur et règles de pare-feu d'IbexWall. L'annulation de plusieurs modifications va de la plus récente à la plus ancienne.

L'instantané ne contient que ce qu'IbexWall a modifié : une annulation ne peut donc pas viser un fichier ou une table appartenant à votre distribution ou à un autre programme.

IbexWall se rétablit aussi tout seul. Si le démon est interrompu au milieu d'une application, le démarrage suivant annule la transaction. Si une modification échoue en cours de route, elle est annulée.

## Ce qu'elle ne peut pas restaurer

Tout n'est pas annulable, et IbexWall le dit avant que vous appliquiez.

- Certaines modifications ne peuvent être annulées qu'après un redémarrage. L'interdiction de charger un autre noyau en est une : le plan avertit « Cela ne peut pas être annulé avant le redémarrage de l'ordinateur. »
- Les modifications totalement irréversibles portent un avertissement et demandent un consentement supplémentaire. Elles sont exclues de la promesse que tout est réversible, et l'assistant IA ne peut jamais les proposer.
- Ce que vous faites en dehors d'IbexWall, comme installer un paquet vous-même, ne figure dans aucun instantané.

## La chaîne d'audit

IbexWall tient un journal d'audit des modifications dans lequel chaque entrée contient une empreinte de la précédente. Si une ligne est supprimée ou modifiée, la chaîne se rompt. Vérifiez-la avec :

```sh
ibexctl audit verify
```

La commande affiche `audit chain valid (N entries)` ou indique où la chaîne est rompue. Chaque entrée nomme qui a agi (votre utilisateur, le client d'un assistant ou IbexWall lui-même), l'empreinte du plan et le résultat.

:::caution
La chaîne détecte l'altération ; elle ne l'empêche pas. Une personne disposant des droits root sur votre machine peut toujours tronquer le journal. Voir le [Modèle de sécurité](/fr/concepts/security-model/).
:::
