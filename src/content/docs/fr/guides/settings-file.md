---
title: "Le fichier de réglages"
description: "Enregistrez les réglages propres à IbexWall dans un fichier, conservez-le dans une sauvegarde et restaurez-les."
sidebar:
  order: 8
---

IbexWall peut enregistrer ses propres réglages dans un seul fichier JSON lisible, pour une sauvegarde, une réinstallation ou un second ordinateur. Importer un fichier ne modifie jamais l'ordinateur : cela écrit les réglages d'IbexWall, puis vous vérifiez et appliquez sur chaque écran, comme pour toute modification.

## Ce que contient le fichier

- Les réglages que vous avez choisis et ceux du profil actif.
- Les plugins activés.
- Les noms de vos points de restauration. Ils sont là pour que vous les lisiez : les instantanés correspondants restent sur l'ordinateur qui les a créés, et une importation ne crée pas de points de restauration.
- Une empreinte, pour qu'un fichier tronqué ou modifié soit refusé.

Le fichier ne contient ni clés d'accès, ni matériel cryptographique, ni historique, ni instantanés. La politique d'une organisation et ses verrous n'en font jamais partie.

## Dans l'application

Ouvrez les **Réglages** et cherchez **Fichier de réglages** (depuis la 0.5.1).

- **Enregistrer dans un fichier** écrit `ibexwall-state-DATE.json` dans votre dossier personnel, lisible par vous seul, et affiche le chemin. Il n'écrase jamais un fichier antérieur.
- **Choisir un fichier à importer** montre ce que le fichier modifierait. Rien n'est écrit tant que vous ne choisissez pas **Importer**. Votre bureau peut demander un mot de passe administrateur.

## En ligne de commande

Disponible depuis la 0.5.0 ; avant la 0.5.1, la liste affichée avant l'importation omettait certaines différences :

```sh
ibexctl export ibexwall-state.json
ibexctl import ibexwall-state.json --dry-run
ibexctl import ibexwall-state.json
```

`import` affiche toujours d'abord ce qui diffère, puis demande avant d'écrire. `--yes` saute la question.

## Ce qu'écrit une importation

L'importation remplace vos réglages et les réglages de profil par ceux du fichier : un réglage absent du fichier disparaît donc. La liste affichée avant l'importation l'inclut.

Un réglage verrouillé par votre organisation conserve la valeur de cet ordinateur, et la liste le nomme. Un fichier qui contient une politique d'organisation est refusé, tout comme un fichier qui nomme un plugin que cette version d'IbexWall ne possède pas.
