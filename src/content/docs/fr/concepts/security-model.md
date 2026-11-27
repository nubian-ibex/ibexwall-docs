---
title: "Modèle de sécurité"
description: "Qui peut faire quoi dans IbexWall, comment les plugins sont contenus et contre quoi il ne protège pas."
sidebar:
  order: 4
---

IbexWall exécute un démon en root, il vaut donc la peine de savoir exactement à quoi ce démon fait confiance et à quoi il ne le fait pas.

## Qui peut faire quoi

Le démon écoute sur un socket Unix, `/run/ibexwall/core.sock`. Tout utilisateur local peut s'y connecter, mais chaque méthode est vérifiée par polkit, le même système qui affiche la demande de mot de passe sur votre bureau. Si polkit ne peut pas répondre, la requête est refusée.

Une action qui demande un mot de passe ne le réclame que si le programme appelant le demande. L'application de bureau le fait toujours : une modification affiche donc la fenêtre de mot de passe de votre bureau, et la réponse est conservée quelques minutes. `ibexctl` le fait quand il s'exécute dans un terminal (`--no-ask-password` le désactive). Le serveur MCP ne le fait jamais : une suggestion qu'il laisse demande toujours qu'une personne l'approuve dans l'application. Sans fenêtre à afficher, comme en SSH, la modification répond qu'un mot de passe est nécessaire et rien ne se passe ; utilisez alors `sudo ibexctl`.

Un administrateur peut permettre à des comptes choisis de modifier IbexWall sans saisir de mot de passe : ajoutez-les au groupe `ibexwall-admins` (`sudo gpasswd -a NAME ibexwall-admins`). Une règle polkit accorde à ce groupe toutes les actions d'IbexWall sauf celle du fournisseur de politiques. Le groupe est livré vide, rien ne change donc tant que personne n'y est ajouté, et retirer un compte lui retire l'accès.

Les actions polkit définies par IbexWall sont :

- `com.ibexwall.read` : lire l'état, les constats et les événements. Autorisée pour la session de bureau active.
- `com.ibexwall.plan` : simuler une modification. Autorisée pour la session de bureau active.
- `com.ibexwall.apply` : appliquer et confirmer des modifications. Demande un mot de passe administrateur.
- `com.ibexwall.rollback` : annuler des modifications. Demande un mot de passe administrateur.
- `com.ibexwall.plugins.manage` : activer ou désactiver des plugins. Demande un mot de passe administrateur.
- `com.ibexwall.apps.decide` : répondre à une question « veut accéder à Internet ». Autorisée pour la session active.
- `com.ibexwall.proposals.create` : créer une proposition de modification, pour les assistants. Autorisée pour la session active.
- `com.ibexwall.proposals.decide` : approuver ou rejeter une proposition. Demande un mot de passe administrateur.
- `com.ibexwall.export` : exporter la configuration et les données. Autorisée pour la session active.
- `com.ibexwall.policy.provider` : fournir la politique d'organisation. Non accordée aux utilisateurs de bureau.

Comme la question « veut accéder » et la file des propositions sont autorisées pour la session active, un assistant peut laisser une suggestion, mais seul un administrateur authentifié peut l'approuver.

## Le groupe des assistants

Les utilisateurs qui exécutent un assistant IA sont ajoutés au groupe `ibexwall-assistants`. Une règle polkit accorde à ce groupe trois actions : lire, planifier et créer des propositions. Rien d'autre. Appliquer, annuler, gérer les plugins et décider d'une proposition restent derrière un mot de passe. Retirer l'utilisateur du groupe lui retire l'accès. Les détails sont dans [Connecter une IA](/fr/guides/connect-an-ai/).

## Les plugins proposent, le cœur exécute

Un plugin s'exécute comme un processus à part, dans une unité isolée, et ne peut que décrire une modification. Le cœur la confronte au manifeste signé du plugin :

- Les fichiers ne peuvent être écrits que dans les dossiers listés, sans suivre les liens symboliques.
- Les commandes s'exécutent avec une liste d'arguments fixe tirée du manifeste, sans shell et sans texte du plugin inséré.
- Les réglages du noyau et les noms des règles de pare-feu sont limités à ce que liste le manifeste.

Les unités systemd des plugins sont générées à partir de leurs manifestes, jamais reprises du plugin lui-même. Un manifeste altéré échoue à la vérification de sa signature et est refusé.

## Confinement avec AppArmor et SELinux

Au-delà de l'isolation de systemd, IbexWall fournit des politiques pour les programmes les plus exposés à des entrées non fiables.

- **Résolveur :** ses propres répertoires, le port 53 sur la boucle locale, du TLS sortant, aucune exécution de programme.
- **Serveur MCP :** ses propres répertoires, le socket de contrôle et un socket TCP à l'écoute. Il ne peut pas appliquer une modification, et la politique ne le lui permet pas.
- **Plugins :** lisent le système, conservent leur propre socket et n'écrivent rien. AppArmor interdit explicitement la lecture de `.ssh` et `.gnupg`.

Le démon n'est confiné que sous AppArmor, avec un profil généré à partir des manifestes des plugins. Sous SELinux, il reste dans le domaine des services du système, car une politique listant chaque fichier qu'il peut réparer n'ajouterait aucune protection que les plans, les instantanés, polkit et les manifestes n'apportent pas déjà.

Les profils AppArmor sont attachés par les unités : un programme que vous lancez vous-même, comme un serveur MCP exécuté via stdio par le client d'un assistant, n'est pas confiné. Arch ne fournit aucune politique.

## Ce contre quoi il ne protège pas

IbexWall ne prétend pas offrir une protection totale.

- **Un attaquant qui a déjà les droits root.** Root peut arrêter le démon, modifier le journal d'audit et supprimer la table du pare-feu. IbexWall défend la frontière entre vos programmes utilisateur et le système, pas contre le propriétaire du système.
- **Compromission du noyau, accès physique et implants dans les micrologiciels.** IbexWall signale le Secure Boot et l'état associé mais ne peut pas se défendre contre eux.
- **Contournements d'eBPF.** Comme avec tout pare-feu d'hôte, des contournements existent. IbexWall superpose eBPF et nftables et documente les limites.
- **Un client DNS avec son propre résolveur chiffré.** Une application disposant de son propre client DoH et d'un point d'accès qu'IbexWall ne connaît pas peut encore contourner le blocage au niveau DNS.
- **Des utilisateurs locaux hostiles sur une machine partagée.** Les règles d'autorisation supposent un seul utilisateur de bureau. Le durcissement de serveurs multi-utilisateurs n'est pas dans la version 1.0.
- **Un assistant trompeur.** Un modèle peut rédiger une justification convaincante pour une mauvaise modification. C'est pourquoi vous approuvez le plan, pas les mots.

Signalez une vulnérabilité en privé via [GitHub Security Advisories](https://github.com/nubian-ibex/ibexwall/security/advisories/new).
