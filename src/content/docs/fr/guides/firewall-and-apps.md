---
title: "Pare-feu et applications"
description: "Contrôlez qui peut joindre votre ordinateur et quels programmes peuvent se connecter au réseau."
sidebar:
  order: 2
---

IbexWall dispose de deux contrôles distincts. **Pare-feu** décide quelles connexions venant d'autres ordinateurs peuvent entrer. **Applications et réseau** décide lesquels de vos programmes peuvent sortir.

## Le pare-feu entrant

L'écran Pare-feu agit par l'intermédiaire du pare-feu que votre système utilise déjà. Si firewalld ou ufw est en cours d'exécution, IbexWall lui demande d'effectuer la modification, la règle apparaît donc aussi dans cet outil. L'écran indique « Géré par firewalld » ou « Géré par ufw ». En l'absence des deux, il peut proposer sa propre protection dans `table inet ibexwall`.

Les commandes du pare-feu sont désactivées au départ. L'écran indique « Les commandes du pare-feu sont désactivées » et un bouton les active. La lecture de l'état actuel fonctionne dans les deux cas.

### Le pare-feu installé par votre système est désactivé

Ubuntu fournit ufw installé et désactivé, et certains systèmes ont firewalld installé mais désactivé. L'écran indique alors « Le pare-feu est désactivé », avec un interrupteur qui reflète l'état réel du pare-feu. IbexWall l'active par le gestionnaire lui-même (`ufw enable`, ou activation et démarrage de `firewalld.service`), de sorte que `ufw status` et `firewall-cmd --state` concordent. Il autorise d'abord les services TCP qui écoutent sur toutes les adresses, pour qu'une session SSH continue de fonctionner ; décochez « Garder joignable ce qui écoute » pour sauter cette étape. Vous avez le compte à rebours habituel pour conserver ou annuler la modification, et une annulation désactive à nouveau le gestionnaire.

En ligne de commande : `ibexctl plan net.firewall --set enable_manager=true`. Pour désactiver un ufw ou un firewalld en cours d'exécution, planifiez `disable_manager=true` ; demander les deux dans un même plan est refusé, tout comme désactiver la protection propre à IbexWall (annulez la modification qui l'a activée).

Activer un pare-feu conserve tous les services TCP qui écoutent sur une adresse autre que la boucle locale, et toujours le port pour lequel sshd est configuré, pour qu'une session distante continue de fonctionner. Un plan qui demande aussi quelque chose d'invalide, comme un port supérieur à 65535, échoue en entier au lieu d'activer le pare-feu en laissant tomber la demande.

### Protection de base

Si rien ne filtre les connexions entrantes, l'écran affiche « Le pare-feu est désactivé » et propose **Activer la protection de base**. Elle refuse les connexions venant d'autres ordinateurs, sauf :

- les connexions que vous avez initiées,
- le trafic local,
- la configuration réseau (DHCP, ICMP),
- les services qui écoutent en ce moment, si vous laissez « Garder joignable ce qui écoute » coché, pour que votre session actuelle continue de fonctionner.

Les interfaces de conteneurs et de VPN sont laissées intactes. Comme cela peut affecter votre réseau, un compte à rebours de confirmation apparaît après l'application.

### Ports et services autorisés

Ajoutez un port (de 1 à 65535, TCP ou UDP) ou un nom de service (lettres, chiffres, tirets et tirets bas, par exemple `http`), et retirez-les des listes des ports et services autorisés. Chaque modification est un plan que vous vérifiez et pouvez annuler.

L'écran affiche aussi les programmes à l'écoute sur toutes les adresses et les règles qu'il a lues mais ne modifie pas.

Retirer le port ou le service utilisé par votre serveur SSH, ou passer au profil Voyage, couperait les nouvelles connexions SSH : le plan est donc refusé. Si c'est vraiment ce que vous voulez, ajoutez `confirm_ssh_cut=true` au plan, par exemple `ibexctl plan net.firewall --set remove=22/tcp --set confirm_ssh_cut=true` ; le compte à rebours habituel l'annule toujours si vous perdez la session.

Certains systèmes autorisent déjà une plage entière. La zone de Fedora Workstation, par exemple, autorise les ports 1025 à 65535 : un port comme 9099 n'a donc besoin d'aucune règle. IbexWall répond « already allowed by port 1025-65535/tcp » au lieu d'en ajouter une, et l'écran liste la plage parmi les règles qu'il ne modifie pas. Ce sont les ports inférieurs à 1025 qui ont besoin d'une règle à cet endroit.

### Profils réseau

Avec firewalld, un profil décide de ce qu'un réseau peut voir de cet ordinateur : Maison, Travail, Public ou Voyage. Voyage ne laisse rien entrer sans demande et ferme aussi SSH. IbexWall liste vos réseaux, suggère un profil et signale les Wi-Fi ouverts. Les profils nécessitent firewalld ; avec ufw ou la table propre à IbexWall, ils sont indisponibles.

En ligne de commande :

```sh
ibexctl firewall status
ibexctl firewall allow 8080/tcp
ibexctl firewall allow service:http --yes
ibexctl firewall deny 8080/tcp
ibexctl firewall profile
ibexctl firewall profile travel --yes
```

Sans `--yes`, la commande affiche le plan et n'applique rien.

## Contrôle réseau par programme

Le moniteur de connexions observe quel programme se connecte où. Il fonctionne après l'installation. S'il est désactivé, l'écran Applications et réseau indique « Le moniteur de connexions est désactivé » et propose **Activer le moniteur de connexions** (il demande votre mot de passe) ; `ibexctl apps monitor on` et `ibexctl apps monitor off` font de même. Si vous le désactivez, il le reste après les mises à niveau.

L'écran Applications et réseau liste les programmes à partir de leur première connexion et montre où chacun se connecte, avec les nombres et les heures. Chaque programme a un mode :

- **Autoriser :** accès libre à Internet.
- **Surveiller :** accès libre, mais tout est enregistré.
- **Demander :** vous décidez à chaque nouvelle destination.
- **Bloquer :** aucun accès à Internet.

Une valeur par défaut s'applique aux programmes dont personne n'a décidé. Définissez-la, comme le mode de n'importe quel programme, depuis la ligne de commande :

```sh
ibexctl apps list
ibexctl apps default ask
ibexctl apps set APP_KEY block
```

Utilisez la clé affichée par `apps list`.

### Demander à la première connexion

En mode Demander, le premier paquet d'une nouvelle connexion est retenu et une question apparaît : « PROGRAM veut accéder à Internet », avec la destination, le programme et l'adresse. Choisissez **Autoriser** ou **Bloquer**, et la durée de mémorisation : toujours pour cette application, seulement pour cette destination ou seulement cette fois.

Si vous ne répondez pas à temps (30 secondes par défaut), la connexion passe. Le compte à rebours est affiché. Vous pouvez aussi répondre avec `ibexctl prompts list` et `ibexctl prompts answer ID allow --scope destination`.

Demander et Bloquer nécessitent que le moniteur de connexions soit en cours d'exécution. Demander ne peut pas retenir les connexions d'un conteneur : autorisez-les ou bloquez-les plutôt. Si le moniteur est désactivé, l'écran l'indique et rien n'est bloqué.

### La notification de l'agent

L'agent de session, installé avec le paquet de bureau, affiche la question sous forme de notification sur votre bureau. Il vous signale aussi un portail captif, comme décrit dans [DNS sécurisé](/fr/guides/secure-dns/).

Pour les applications Flatpak, **Bloquer l'accès réseau** utilise une surcharge Flatpak réversible. Cela fonctionne pour les applications Flatpak installées pour tout le système, pas pour les installations d'un seul utilisateur.

L'interrupteur suit toujours le pare-feu lui-même. Tant qu'il est désactivé, les commandes de ports, de services et de profils sont masquées, pour que rien ne puisse être modifié sans pare-feu en cours d'exécution. L'activer ou le désactiver, comme toute modification, ouvre le panneau de vérification : **Vérifier** montre exactement ce qui changerait (rien ne change encore), **Appliquer** l'exécute, et **Conserver** met fin au compte à rebours. Désactiver un ufw ou un firewalld en cours d'exécution est une modification que vous pouvez annuler depuis l'Historique, ce qui le réactive. La protection nftables propre à IbexWall n'a pas d'interrupteur d'arrêt : annulez la modification qui l'a activée.
