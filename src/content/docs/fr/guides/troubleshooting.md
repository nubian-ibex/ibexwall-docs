---
title: "Dépannage"
description: "Que vérifier quand IbexWall ne répond pas, qu'un plugin échoue, qu'une modification est annulée ou que le réseau s'arrête."
sidebar:
  order: 7
---

## Le démon ne répond pas

La fenêtre indique « Impossible de joindre le service IbexWall », ou `ibexctl` affiche `cannot reach ibexwalld at /run/ibexwall/core.sock`. Vos protections continuent de fonctionner : la fenêtre ne peut simplement pas lire leur état.

```sh
systemctl status ibexwalld.socket ibexwalld.service
journalctl -u ibexwalld -b
```

Le socket doit être actif. Le démon est démarré par le socket la première fois qu'une connexion arrive, `ibexctl status` le démarrera donc. Si le socket n'est pas actif, démarrez-le avec `sudo systemctl start ibexwalld.socket`. Si le démon ne démarre pas, le journal en donne la raison.

Si le message est « Autorisation nécessaire », votre compte n'a pas le droit de lire cette information. Demandez à un administrateur d'autoriser l'action polkit nommée dans le message.

## Aucun nom ne se résout après un changement de configuration DNS

Si l'ordinateur a cessé d'utiliser la configuration DNS pour laquelle le DNS sécurisé a été appliqué (systemd-resolved supprimé ou désactivé, `/etc/resolv.conf` remplacé), le blocage du DNS non chiffré reste en place et il se peut que rien ne réponde. Annulez les modifications du DNS sécurisé, de la plus récente à la plus ancienne, dans l'**Historique** ou en ligne de commande :

```sh
ibexctl history
sudo ibexctl rollback TRANSACTION_ID
```

Depuis la 0.7.0, l'écran DNS sécurisé signale cet état, y compris juste après un redémarrage. Sur les versions antérieures, il peut afficher le dernier résultat d'avant la modification tant que vous n'appuyez pas sur **Vérifier maintenant**. L'annulation peut réactiver systemd-resolved, car c'était son état quand la modification a été appliquée.

## La fenêtre s'ouvre vide

Sur certaines configurations graphiques, la vue web qui dessine la fenêtre n'affiche rien. Dans des invités VMware et VirtualBox avec une session X11, IbexWall s'en charge tout seul depuis la 0.6.0. Ailleurs, ou sur une version antérieure, lancez-le en désactivant le moteur de rendu WebKitGTK en cause :

```sh
WEBKIT_DISABLE_DMABUF_RENDERER=1 ibexwall-desktop
```

Si cela aide, veuillez signaler votre carte graphique. La [page de Tauri sur les problèmes graphiques sous Linux](https://v2.tauri.app/develop/debug/linux-graphics/) liste d'autres contournements.

## Une modification demande un mot de passe, ou échoue sans le demander

Activer un plugin, modifier le pare-feu ou le DNS et annuler une modification demandent un administrateur de l'ordinateur. L'application affiche « En attente d'autorisation » et votre bureau ouvre sa fenêtre de mot de passe ; saisissez-y votre mot de passe. Si la fenêtre est derrière une autre, cherchez-la dans la barre des tâches.

- « La modification n'a pas été autorisée » : le mot de passe était faux, la fenêtre a été fermée ou votre compte n'est pas administrateur. Demandez à un administrateur, ou faites-en saisir un son mot de passe.
- « aucune fenêtre de mot de passe n'a pu s'afficher » : aucun agent d'authentification ne tourne dans votre session. C'est le cas via SSH, sur une console texte et avec certains gestionnaires de fenêtres minimalistes. Effectuez la modification avec `sudo ibexctl`, ou démarrez un agent polkit avec votre gestionnaire de fenêtres.
- `ibexctl` affiche `AuthenticationRequired` : il a été exécuté sans terminal ou avec `--no-ask-password`. Exécutez-le dans un terminal, ou avec `sudo`.

## Un plugin affiche une erreur

Un plugin qui ne répond plus est redémarré et marqué comme dégradé. `ibexctl status` liste ce qui est dégradé. Chaque plugin tourne dans sa propre unité :

```sh
systemctl status ibexwall-plugin-dns.service
journalctl -u ibexwall-plugin-dns -b
```

Remplacez `dns` par le nom court du plugin (`net.dns` correspond à `ibexwall-plugin-dns`). Un plugin « Non compatible avec ce système » ne s'applique pas à votre distribution. Si un plugin est refusé parce que la signature de son manifeste ne se vérifie pas, les fichiers du paquet ont été modifiés ; réinstallez le paquet et [vérifiez votre téléchargement](/reference/release-verification/).

Les plugins qui s'appuient sur des outils externes (ClamAV, nmap, Lynis et d'autres) signalent que l'outil manque tant que vous ne l'avez pas installé.

## Une modification a été annulée

Ouvrez l'**Historique**. « Annulée » signifie que vous ou un délai d'expiration l'avez annulée. « Échec (annulée) » signifie que l'application ne s'est pas terminée, IbexWall a donc tout remis en place. Une modification pouvant affecter votre réseau et non confirmée à temps s'annule toute seule ; c'est voulu. Appliquez-la à nouveau et appuyez sur **Conserver les modifications** avant la fin du compte à rebours.

## Vous avez perdu le réseau

Les modifications qui peuvent couper le réseau (règles de pare-feu, DNS sécurisé, mode d'urgence) s'annulent d'elles-mêmes si vous ne les confirmez pas, par défaut après 60 secondes. Attendez la fin du compte à rebours. Si vous ne pouvez pas utiliser la fenêtre, `ibexctl history` et `ibexctl rollback TRANSACTION_ID` fonctionnent depuis un terminal.

Si le démon lui-même s'arrête, IbexWall laisse passer le trafic (échec ouvert) : le réseau continue de fonctionner. Si le résolveur du DNS sécurisé échoue trois fois en 60 secondes, un mécanisme de secours rétablit le résolveur du système. Si vous êtes sur le réseau d'un hôtel ou d'un aéroport, voir les étapes pour les portails captifs dans [DNS sécurisé](/fr/guides/secure-dns/).

## Refus de SELinux ou d'AppArmor

Sur Fedora, recherchez les refus avec :

```sh
sudo ausearch -m avc -ts recent
```

Sur Ubuntu et Debian :

```sh
sudo journalctl -k | grep -i apparmor
```

Les politiques ont été éprouvées sans aucun refus sur l'ensemble de la charge de travail : un refus mérite donc un rapport de bogue. Joignez la ligne. Pour écarter la politique, vous pouvez retirer `ibexwall-selinux` ou `ibexwall-apparmor` ; le reste d'IbexWall continue de fonctionner.

## Où se trouvent les journaux

- `journalctl -u ibexwalld` : le démon.
- `journalctl -u ibexwall-plugin-NAME` : un plugin.
- `journalctl -u ibexwall-dns` : le résolveur du DNS sécurisé.
- `journalctl -u ibexwall-monitor` : le moniteur de connexions.
- `journalctl -u ibexwall-mcp` : le serveur MCP.
- `journalctl --user -u ibexwall-agent` : l'agent de session qui affiche les notifications.

Les journaux d'IbexWall ne contiennent ni secrets ni noms interrogés en DNS.

## Signaler un problème

Ouvrez un ticket sur [github.com/nubian-ibex/ibexwall/issues](https://github.com/nubian-ibex/ibexwall/issues) avec :

- la sortie de `ibexctl status`,
- votre distribution et sa version,
- ce que vous avez fait, ce que vous attendiez et ce qui s'est passé,
- les lignes pertinentes du journal.

Relisez d'abord ce que vous collez. Retirez les clés d'accès (`ibx_...`), les profils VPN et les clés privées, ainsi que tout ce qui contient votre nom ou des adresses que vous voulez garder privées. IbexWall masque les fichiers privés dans les aperçus, mais l'historique de votre terminal est à vérifier par vous.

Pour signaler un problème de sécurité, n'ouvrez pas de ticket public. Utilisez [GitHub Security Advisories](https://github.com/nubian-ibex/ibexwall/security/advisories/new).
