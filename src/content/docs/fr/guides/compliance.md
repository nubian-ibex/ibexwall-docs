---
title: "Conformité"
description: "Indiquez quels contrôles techniques d'un référentiel cette machine respecte, lesquels elle ne respecte pas et lesquels demandent une personne."
sidebar:
  order: 2
---

L'écran **Conformité** répond à une question par référentiel : quels contrôles techniques cette machine respecte-t-elle en ce moment, lesquels ne respecte-t-elle pas, et lesquels un logiciel ne peut-il pas trancher.

La conformité signifie que les contrôles techniques mappés tiennent sur cette machine. Ce n'est jamais une certification. La certification vient d'un audit indépendant, qui couvre aussi des processus, des personnes et un périmètre qu'aucun programme exécuté sur un seul ordinateur ne peut voir. Chaque écran et chaque export le disent.

## États des contrôles

Chaque contrôle d'un référentiel se trouve dans l'un de six états :

- **Conforme :** toutes les vérifications requises ont réussi et sont à jour.
- **Non conforme :** au moins une vérification requise a échoué.
- **Non évalué :** une vérification requise est absente, périmée ou inconnue. Ce n'est jamais une réussite.
- **À attester :** le contrôle est organisationnel, un logiciel ne peut donc pas le trancher. Une personne enregistre une déclaration, un responsable et une échéance.
- **Non applicable :** toutes les vérifications requises le disent.
- **Avec exception :** un risque qu'un responsable désigné a accepté, avec une date d'expiration. Il est affiché à part et n'est jamais compté comme conforme. Une exception expirée revient à l'état réel.

Un référentiel affiche le nombre de contrôles dans chaque état, jamais un seul pourcentage qui masquerait les groupes non évalués et à attester.

## Comment ça fonctionne

Un profil mappe un référentiel aux vérifications que le produit exécute déjà. Le cœur évalue les résultats de vérification enregistrés au regard du profil, des attestations et des exceptions. Il ne produit aucun nouvel effet sur le système : un contrôle en échec renvoie seulement au plan du plugin qui en est responsable, et ce plan passe par la vérification, l'instantané, l'approbation et l'annulation habituels.

L'inconnu n'est jamais une réussite. Une vérification qui n'a pas été exécutée, qui n'a pas pu lire ses données ou qui est plus ancienne que la limite de fraîcheur rend son contrôle non évalué. Les textes sous licence ne sont jamais copiés : chaque contrôle a la formulation propre d'IbexWall, le numéro de référence, une URL et la date de consultation.

## Les référentiels de la première version

Chaque référentiel est décrit, avec ses limites énoncées honnêtement, sur le site du projet à [ibexwall.com/compliance](https://ibexwall.com/compliance/).

- **IbexWall Baseline** est l'ensemble recommandé par le projet lui-même, mappé directement aux vérifications. Aucun texte sous licence, et c'est le choix par défaut que l'application affiche en premier.
- **LGPD (Lei 13.709/2018)** mappe l'article 46, avec l'art. 6 VII et l'art. 49. La loi ne nomme aucun contrôle technique : ce mappage est donc la lecture d'IbexWall, dite clairement.
- **CMN 4.893/2021**, modifié par le CMN 5.274/2025, mappe l'article 3, paragraphe 2, porté à 14 points par la modification. Neuf points sont automatisés ; les cinq autres sont organisationnels et portent un contrôle d'attestation.
- **NIST SP 800-53 Rev. 5** et **NIST SP 800-171 Rev. 3** mappent le sous-ensemble relatif à l'hôte. Les deux sont publics, et le NIST publie les catalogues en OSCAL.
- **ISO/IEC 27001:2022** mappe les contrôles du thème 8 de l'Annexe A qu'un hôte peut démontrer, par numéro et titre uniquement.

Les CIS Benchmarks ne sont pas mappés nativement : la page de certification du CIS indique qu'un produit qui intègre un Benchmark a besoin d'une certification CIS avant toute vente, distribution ou communication commerciale. Exécuter le contenu OpenSCAP de la distribution reste possible, de votre propre initiative. DISA STIG, ANSSI-BP-028 et d'autres contenus OpenSCAP sont accessibles via `system.openscap`, sans mappage par IbexWall.

## Attestation et exceptions

Les contrôles organisationnels demandent une personne. Sur le contrôle, enregistrez une déclaration, un responsable et une date d'expiration. L'état passe à conforme tant que l'attestation est en cours de validité, et revient à « À attester » quand elle expire.

Une exception enregistre un risque accepté, avec un responsable et une échéance. Elle est affichée à part et n'est jamais comptée comme conforme.

## Export

En ligne de commande, `ibexctl compliance export "IbexWall Baseline"` écrit un rapport signé ; `--format csv` et `--format oscal` fournissent les mêmes preuves au format CSV et OSCAL Assessment Results. Le rapport signé contient la date, la version du profil, l'état de chaque contrôle, les résultats bruts des vérifications, les attestations et la tête de la chaîne d'audit, et il est scellé avec une clé de l'appareil, de sorte qu'une copie altérée échoue à la vérification.

## La ligne de commande

```sh
ibexctl compliance list
ibexctl compliance show "IbexWall Baseline"
ibexctl compliance export "IbexWall Baseline"
```

Les profils sont des fichiers YAML sous `/usr/lib/ibexwall/profiles` ; les fichiers d'un opérateur dans `/etc/ibexwall/profiles` prennent le pas sur ceux fournis, à nom identique.
