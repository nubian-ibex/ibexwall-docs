---
title: "Traduire"
description: "Ajoutez une langue à IbexWall ou améliorez-en une ; aucune modification de code n'est nécessaire."
sidebar:
  order: 2
---

L'anglais est la langue source et la langue de repli. IbexWall est livré avec l'anglais, le portugais (Brésil), l'espagnol, le français et l'allemand. Il démarre dans la langue demandée par votre système (d'après `LANG`, ou la première langue de la session qui est fournie), sauf si vous en choisissez une dans les Réglages.

Une langue est un ensemble de fichiers texte et une ligne dans une liste. Vous n'avez pas besoin d'écrire de code pour en ajouter une, à part deux petites branches de notification décrites ci-dessous.

## Ajouter une langue

Tous les chemins se trouvent dans le [dépôt de l'application](https://github.com/nubian-ibex/ibexwall).

1. Choisissez l'étiquette de langue, par exemple `it`, `ja` ou `pt-PT`. Ajoutez-la à `LOCALES` dans `crates/ibexwall-proto/src/names.rs`.
2. Copiez `ui/locales/en/ui.ftl` vers `ui/locales/TAG/ui.ftl` et traduisez-le.
3. Pour chaque plugin qui possède `plugins/ID/locales/en.ftl`, copiez-le vers `plugins/ID/locales/TAG.ftl` et traduisez-le.
4. Dans chaque `plugins/ID/plugin.toml`, ajoutez `TAG = "..."` sous `[name]` et sous `[description]`. Exécutez ensuite `cargo xtask devkey` pour signer à nouveau les manifestes.
5. Dans `catalog/hardening.json`, ajoutez `TAG` au `title`, au `summary` et au `breaks` de chaque élément.
6. Vérifiez votre travail :

   ```sh
   node scripts/check-locales.mjs TAG
   cargo nextest run -p ibexwall-proto
   ```

   Les deux listent ce qui manque.

L'application trouve une langue par le nom du dossier sous `ui/locales`, et le sélecteur de langue affiche chaque langue sous son propre nom.

Le menu de la zone de notification et les notifications de l'agent de session sont dans `ui/src-tauri/src/lib.rs` et `crates/ibexwall-agent/src/main.rs`. Ajoutez une branche pour votre langue dans chacun.

Pour améliorer une langue existante, modifiez ses fichiers aux mêmes endroits et exécutez les mêmes vérifications.

## Règles pour le texte

Les fichiers texte utilisent le format Fluent. Respectez ces règles et le vérificateur ne dira rien.

- Conservez chaque `{ $variable }`. Vous pouvez la déplacer dans la phrase.
- Un choix, comme `{ $n -> [one] ... *[other] ... }`, doit placer chaque variante sur sa propre ligne. Sinon Fluent abandonne le message entier sans rien dire. Le vérificateur le signale.
- Ne traduisez pas les noms de produits, les commandes, les chemins de fichiers, les noms d'unités ni quoi que ce soit entre accents graves.
- N'utilisez ni le tiret cadratin ni le tiret demi-cadratin. Utilisez une virgule, deux-points ou deux phrases.
- Utilisez le même mot pour la même idée partout (pare-feu, instantané, durcissement). Le glossaire de chaque langue est le choix déjà fait dans son `ui.ftl` ; lisez-le avant de commencer.
- Gardez un ton calme, simple et court. Dites ce qui se passe et ce que la personne peut faire.

## Envoyer

Envoyez votre travail sous forme de pull request. Chaque commit doit être signé (`git commit -s`) ; voir [Contribuer](/fr/contributing/). Si vous hésitez sur un terme, ouvrez tout de même la pull request et posez la question dedans.
