---
title: "Durcissement"
description: "Choisissez des réglages recommandés du noyau, du réseau, du système de fichiers et des modules, examinez-les et appliquez-les en un seul plan."
sidebar:
  order: 1
---

L'écran **Durcissement** liste 26 réglages issus de guides de sécurité publiés, comme le Linux Hardening Guide de madaidans, la documentation du noyau Linux et les recommandations de l'ANSSI pour les systèmes GNU/Linux. Pour chacun, vous voyez d'où il vient et ce qu'il peut casser. Vous cochez ceux que vous voulez, vous examinez la modification et vous l'appliquez.

Le haut de l'écran vous indique combien sont déjà en place, par exemple « 2 réglages recommandés sur 26 sont déjà en place. »

## Les domaines

Les réglages sont regroupés par domaine : Noyau, Mémoire, Fichiers et montages, et Réseau. Chacun affiche un statut :

- **En place :** le réglage est déjà conforme à la recommandation.
- **Non appliqué :** il ne l'est pas, et vous pouvez le cocher.
- **Indéterminé :** IbexWall n'a pas pu lire la valeur actuelle.

L'application passe par le plugin responsable du réglage : Durcissement du noyau (`system.sysctl`) pour les paramètres du noyau, Modules du noyau (`system.modules`) pour les blocages de modules et Montages temporaires (`system.mounts`) pour `/tmp`.

## Niveaux de risque

Chaque réglage porte l'une de trois étiquettes :

- **Risque faible :** aucun effet connu en usage normal.
- **Peut affecter certains programmes :** un programme que vous utilisez peut se comporter différemment.
- **Peut casser des choses :** attendez-vous à ce que quelque chose cesse de fonctionner. Lisez d'abord ce qu'il peut casser.

Un réglage qui peut casser quelque chose affiche une ligne « Peut casser ». Exemples tirés de la liste :

- Désactiver les bacs à sable non privilégiés (user namespaces) arrête Flatpak, les bacs à sable de Chromium et de Firefox, les conteneurs sans root et de nombreuses AppImages.
- Bloquer les systèmes de fichiers réseau ou le Bluetooth arrête tout ce qui les utilise.
- Ne pas exécuter de programmes depuis `/tmp` peut arrêter les installateurs et les outils qui y décompressent leurs fichiers.
- Rejeter les paquets à adresse source falsifiée peut casser certains VPN et les machines ayant plusieurs routes réseau.
- Ignorer les annonces de routeur IPv6 peut arrêter IPv6 sur la plupart des réseaux domestiques.
- Réserver eBPF aux administrateurs arrête les outils qui chargent eBPF sans privilèges. IbexWall lui-même n'est pas concerné.

Un réglage, l'interdiction de charger un autre noyau pendant l'exécution (`kexec`), ne peut pas être annulé avant le prochain redémarrage. Sa description le précise.

## Ce qui est coché pour vous

Quand vous ouvrez l'écran, IbexWall coche les réglages recommandés qui manquent encore, c'est-à-dire ceux marqués à faible risque ou seulement « peut affecter certains programmes » et que les guides conseillent pour la plupart des ordinateurs. Quinze des 26 sont recommandés en ce sens. Les onze autres sont décochés au départ, y compris tous ceux étiquetés « Peut casser des choses ». Vous pouvez cocher ou décocher ce que vous voulez.

## Appliquer en un seul plan

1. Cochez les réglages voulus.
2. Appuyez sur **Examiner la modification**. IbexWall construit un seul plan pour tous. Une ligne vous rappelle combien de vos choix peuvent affecter des programmes que vous utilisez.
3. Lisez l'aperçu et les notes « Ce que cela peut affecter ».
4. Appuyez sur **Appliquer**, avec le nombre de réglages sur le bouton, et approuvez avec votre mot de passe.
5. Si une modification demande confirmation, appuyez sur **Conserver les modifications**. Sinon, elle est annulée à la fin du compte à rebours.

Les réglages appartenant à des plugins différents sont appliqués plugin par plugin. Si la modification d'un plugin ne tient pas, l'écran indique « La modification pour ... n'a pas tenu, donc le reste n'a pas été appliqué. »

## Blocages d'éléments en cours d'utilisation

Le blocage des systèmes de fichiers réseau, des systèmes de fichiers rares ou du Bluetooth est refusé tant que quelque chose en dépend : une entrée dans `/etc/fstab` (une entrée marquée `noauto` ne compte pas), un système de fichiers monté en ce moment, ou un clavier ou une souris Bluetooth connectés. Bloquer un module NFS alors que `/home` est un montage NFS arrêterait le prochain démarrage sur l'interpréteur de secours, le plan nomme donc ce qui l'utilise. Si vous en êtes sûr, planifiez-le avec `confirm_in_use=true`, par exemple `ibexctl plan system.modules --set 'block=["bluetooth"]' --set confirm_in_use=true`.

## Désactiver les mots de passe SSH

`ibexctl plan system.ssh --set password_auth=false` est refusé sauf si un compte qui peut se connecter possède une clé autorisée, car sans elle vous ne pourriez plus vous connecter. La commande désactive aussi la connexion keyboard-interactive, qui demanderait encore le mot de passe. Sur Ubuntu et Debian, AppArmor empêche le plugin de lire `~/.ssh`, il ne peut donc pas voir vos clés : vérifiez à la main qu'une clé fonctionne, puis ajoutez `--set confirm_keys=true`.

## Annuler

**Tout annuler** revient sur tout ce que cette application a fait. Vous pouvez aussi annuler une seule modification depuis l'[Historique](/fr/concepts/plans-and-rollback/).

## En savoir plus sur chaque réglage

Le site du projet décrit chaque réglage, avec ses sources, à [ibexwall.com/hardening](https://ibexwall.com/hardening/). Chaque ligne de l'application propose aussi un lien « En savoir plus sur ce réglage ».
