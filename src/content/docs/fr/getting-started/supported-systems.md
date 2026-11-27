---
title: "Systèmes pris en charge"
description: "Sur quelles distributions, environnements de bureau et systèmes dérivés IbexWall fonctionne, et le niveau de couverture de chacun."
sidebar:
  order: 3
---

## Couvert par la matrice de tests

Chaque version exécute des tests automatisés sur machines virtuelles pour celles-ci :

- Fedora 44 et 45
- Ubuntu 24.04 LTS et 26.04
- Debian 13
- Arch Linux

Bureaux de la matrice : GNOME, KDE Plasma et Hyprland, avec Xfce au mieux, sur Wayland et X11.

## Vérifié à la main (2026-11, v0.7.x)

Sur de vrais bureaux, nous avons installé IbexWall, exécuté l'assistant de première utilisation, les vérifications, la demande de mot de passe, l'agent de session à la connexion et une annulation, et exécuté les analyses que les outils de chaque machine permettent (nmap, rkhunter, ClamAV et YARA) :

- Fedora 45, KDE Plasma (Wayland)
- Ubuntu 26.10, KDE Plasma (Wayland)
- Debian 13, GNOME (Wayland)
- EndeavourOS (Arch), KDE Plasma (Wayland)

L'application et la ligne de commande ont aussi lancé des analyses sur tous ceux-ci.

## Couverture partielle

- openSUSE Leap 16.1 : le paquet principal fonctionne (service, vérifications et piste d'audit vérifiés). Le paquet du bureau n'est pas encore installable, car la dépendance à WebKitGTK y porte un autre nom ; le soutien est prévu.
- Les analyses avec SELinux en mode strict sont vérifiées sur Fedora, avec le module `ibexwall-selinux` livré par le paquet.

## Connu pour ne pas fonctionner

- **Systèmes sans systemd**, comme Gentoo, Calculate Linux ou antiX : les binaires fonctionnent, mais le service, les plugins et leur isolation sont des services systemd, et ce sont eux qui gardent tout réversible. Aucun soutien d'OpenRC n'est prévu.
- **Noyaux sans BTF** : le moniteur de connexions derrière « Apps et réseau » fonctionne en mode dégradé.
- **Systèmes serveurs immuables**, comme Flatcar : pas de session graphique ni de gestionnaire de paquets pour installer les paquets.

## Distributions dérivées

Une dérivée d'une famille couverte fonctionne quand elle fournit systemd, polkit et nftables, comme EndeavourOS et Omarchy (Arch). Les modules de confinement suivent la base : AppArmor pour les dérivées de Debian et Ubuntu, SELinux pour celles de Fedora et RHEL. Sur une dérivée, installez les paquets construits pour sa base et signalez tout comportement différent.
