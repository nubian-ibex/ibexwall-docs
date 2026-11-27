---
title: "Installer IbexWall"
description: "Installez les paquets IbexWall sur Fedora, Ubuntu, Debian ou Arch Linux."
sidebar:
  order: 1
---

:::note
Ces étapes décrivent les paquets de la version 1.0. La version 1.0 n'est pas encore publiée, il n'y a donc rien à télécharger pour l'instant. Les paquets seront joints à chaque version sur la [page des versions GitHub](https://github.com/nubian-ibex/ibexwall/releases). Il n'y a pas encore de dépôt de paquets (COPR, PPA, OBS ou AUR) ; ils sont prévus.
:::

## Distributions prises en charge

IbexWall est testé dans des machines virtuelles sur Fedora, Ubuntu 24.04, Ubuntu 26.04, Debian et Arch Linux. Les distributions qui en dérivent, comme EndeavourOS ou Omarchy du côté d'Arch, devraient fonctionner mais sont vérifiées à la main plutôt que dans la matrice de tests.

IbexWall a besoin de systemd, polkit et nftables. Les paquets en dépendent, votre gestionnaire de paquets les installe donc s'ils manquent.

## Les paquets

IbexWall se compose de trois paquets sur toutes les familles, plus un quatrième facultatif.

- `ibexwall` : le démon (`ibexwalld`), la ligne de commande (`ibexctl`), le résolveur DNS sécurisé, les plugins, les unités systemd, la politique polkit et les utilisateurs dont il a besoin.
- `ibexwall-desktop` : la fenêtre, l'icône de la zone de notification et l'agent de session qui affiche les notifications. Il dépend d'`ibexwall` à la même version, ainsi que de GTK 3 et WebKitGTK 4.1.
- `ibexwall-mcp` : le serveur qui permet à un assistant IA de lire votre état. Vous n'en avez besoin que si vous comptez utiliser [Connecter une IA](/fr/guides/connect-an-ai/).
- `ibexwall-apparmor` sur Debian et Ubuntu, ou `ibexwall-selinux` sur Fedora : des politiques qui confinent le résolveur, le serveur MCP et les plugins. Arch n'en fournit aucune.

Recommandés mais non obligatoires : `chrony` (pour le plugin d'heure sécurisée), et `firewalld` ou `ufw` (pour que l'écran du pare-feu pilote le pare-feu que vous utilisez déjà).

## Fedora

Téléchargez les paquets de la version, puis installez-les depuis le dossier où vous les avez enregistrés.

```sh
sudo dnf install ./ibexwall-*.rpm
```

Cette commande installe tout le contenu du dossier, y compris `ibexwall-selinux`. Si vous n'en voulez que certains, nommez les fichiers au lieu d'utiliser le caractère générique.

## Ubuntu et Debian

```sh
sudo apt install ./ibexwall_*.deb ./ibexwall-desktop_*.deb ./ibexwall-apparmor_*.deb
```

Ajoutez `./ibexwall-mcp_*.deb` si vous voulez le serveur pour assistants. En donnant à `apt` les chemins des fichiers, vous lui permettez de récupérer les dépendances depuis vos dépôts habituels.

## Arch Linux

```sh
sudo pacman -U ibexwall-*.pkg.tar.zst
```

Comme sur Fedora, nommez les fichiers si vous ne les voulez pas tous.

## Ce que l'installation active

L'installation ne fait que créer des utilisateurs et des répertoires, et activer des sockets : le socket de contrôle (`/run/ibexwall/core.sock`) et un socket par plugin. Un socket ne coûte rien tant que rien ne s'y connecte ; systemd démarre alors le programme qui se trouve derrière.

L'installation n'applique aucune modification d'IbexWall. Votre pare-feu, votre DNS, les réglages du noyau et les unités restent tels qu'ils étaient. Toute modification demande toujours un plan et votre approbation. Le résolveur DNS sécurisé, le moniteur de connexions, le serveur MCP et l'agent de session restent arrêtés tant qu'ils ne sont pas utilisés.

## Lancer l'application

Ouvrez **IbexWall** depuis le menu des applications, ou exécutez :

```sh
ibexwall-desktop
```

Sans le paquet de bureau, vous pouvez utiliser la ligne de commande. `ibexctl status` montre que le démon répond, et `ibexctl tui` ouvre une interface dans le terminal. Voir [la ligne de commande](/fr/guides/command-line/).

## Vérifier un téléchargement

Les versions sont accompagnées de sommes de contrôle, de signatures, d'une nomenclature logicielle et d'une attestation de provenance. Vérifiez-les avant d'installer. Les étapes se trouvent dans [Vérification des versions](/reference/release-verification/).

## Mettre à niveau

Installez les paquets plus récents de la même manière que les premiers. La mise à niveau redémarre le démon et les services des plugins avec les nouveaux fichiers. Les modifications que vous avez faites, votre Historique et vos règles de pare-feu sont conservés.

Pour retirer IbexWall, voir [Désinstaller](/fr/guides/uninstall/).
