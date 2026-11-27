---
title: "DNS sécurisé"
description: "Chiffrez vos requêtes DNS, bloquez les domaines de traçage et de logiciels malveillants, et empêchez les navigateurs de le contourner."
sidebar:
  order: 3
---

Votre ordinateur demande à un serveur DNS de transformer les noms en adresses, généralement celui que votre réseau fournit, et ce serveur peut voir et modifier les réponses. Le DNS sécurisé fait tourner sur votre ordinateur un petit résolveur qui envoie ces requêtes à un fournisseur par une connexion chiffrée.

Le DNS sécurisé fonctionne avec systemd-resolved et, depuis la 0.7.0, avec NetworkManager écrivant lui-même `/etc/resolv.conf`. Sur d'autres configurations, rien ne peut être appliqué, et l'écran le dit avant que vous choisissiez quoi que ce soit.

:::caution
Tant que le DNS sécurisé est appliqué, ne changez pas la façon dont l'ordinateur gère le DNS : par exemple, ne supprimez pas et ne désactivez pas systemd-resolved, et ne remplacez pas `/etc/resolv.conf`. Annulez d'abord les modifications du DNS sécurisé dans l'**Historique**. Sinon, le blocage du DNS non chiffré reste en place et il se peut qu'aucun nom ne se résolve. Depuis la 0.7.0, l'écran le dit et vous mène à l'Historique.
:::

## Avec NetworkManager et sans systemd-resolved

Certaines distributions, dont EndeavourOS, laissent NetworkManager écrire lui-même `/etc/resolv.conf`. IbexWall ajoute alors un seul fichier à lui, `/etc/NetworkManager/conf.d/50-ibexwall-dns.conf`, avec un [réglage DNS global](https://networkmanager.dev/docs/api/latest/NetworkManager.conf.html) qui dirige tout le système vers le résolveur local, et demande à NetworkManager de le relire. Annuler la modification, le mécanisme de secours et la suppression d'IbexWall effacent le fichier et rétablissent le comportement précédent.

Tant que le DNS sécurisé y est activé, les serveurs DNS et les domaines de recherche proposés par vos réseaux et VPN ne sont pas utilisés. Pour les noms internes, ajoutez une route de DNS partagé dans [Serveurs personnels](#vos-propres-serveurs-dns-et-ceux-des-entreprises) et écrivez les noms en entier.

IbexWall refuse, en expliquant pourquoi, quand le fichier serait sans effet ou entrerait en conflit avec un autre réglage :

- `/etc/resolv.conf` n'est pas écrit par NetworkManager (un fichier que vous entretenez, ou un lien vers autre chose) ;
- `dns=` a une valeur autre que `default`, `dnsmasq` compris ;
- `rc-manager=` confie `/etc/resolv.conf` à un autre outil ou le laisse non géré ;
- un autre réglage DNS global existe déjà.

## L'activer

Ouvrez **DNS sécurisé**. Le statut affiche « Le DNS sécurisé est désactivé ». Activez le plugin en haut de l'écran, puis choisissez vos réglages dans les onglets : **Fournisseur**, **Listes de blocage**, **Protection** et **Serveurs personnels**. Un point sur un onglet signifie qu'il contient une modification non appliquée. Les modifications de tous les onglets s'additionnent dans la barre du bas (« 2 modifications prêtes ») ; appuyez sur **Vérifier et appliquer** pour voir le plan, l'appliquer et le conserver. Rien ne change tant que vous n'appliquez pas, et la modification peut affecter votre réseau : un compte à rebours vous permet de la conserver ou de l'annuler.

Quand il fonctionne, le statut affiche « Vos requêtes DNS sont chiffrées ».

### Choisir un fournisseur

- **Quad9 :** n'enregistre pas les adresses IP des utilisateurs.
- **Cloudflare :** tronque les adresses IP et les supprime sous 25 heures.
- **AdGuard DNS :** ne traite aucune donnée personnelle, seulement des statistiques d'usage globales.
- **DNS4EU (protecteur) :** voir la documentation du fournisseur sur la vie privée.

Chacun affiche sa juridiction. Lisez la politique du fournisseur avant de vous fier à ces résumés.

### Choisir comment les requêtes sont chiffrées

Le DNS sur TLS est recommandé. Le DNS sur HTTPS, le DNS sur HTTPS avec HTTP/3 et le DNS sur QUIC sont aussi proposés.

### Blocage

Choisissez une liste de blocage, ou Aucune : HaGeZi (Light, Normal, Pro, Pro++, Ultimate), OISD (small, big) ou StevenBlack unified hosts. HaGeZi Pro est celle que ses auteurs recommandent ; Ultimate peut casser des sites. L'écran part de ce qui est appliqué actuellement, vous voyez donc après une modification le fournisseur et la liste choisis. Les listes sont conservées dans `/var/lib/ibexwall-dns/blocklists`, téléchargées en HTTPS, vérifiées nom par nom et remplacées en une seule fois : un téléchargement qui échoue ou qui est vide ne remplace jamais une liste qui fonctionne.

### Refuser le DNS non chiffré

Quand l'option est activée, les programmes ne peuvent pas envoyer de requêtes DNS en clair (port 53) ni DoT (port 853) en contournant le DNS sécurisé. La boucle locale reste ouverte. Le DNS sur HTTPS sur le port 443 ne peut pas être bloqué en bloc ; IbexWall refuse donc aussi, au niveau du résolveur, les points d'accès DoH connus.

### Empêcher les navigateurs de le contourner

Avec votre accord, IbexWall écrit la politique de navigateur qui empêche Firefox, Chrome, Chromium, Brave et Edge d'utiliser leurs propres serveurs DoH. Seuls les navigateurs installés sur cet ordinateur sont touchés, et annuler la modification supprime la politique.

## Portails captifs

Les pages de connexion des hôtels et des aéroports bloquent souvent la connexion chiffrée, la page peut donc ne pas se charger. IbexWall détecte le portail et l'agent affiche une notification avec les étapes : désactivez « Refuser le DNS non chiffré », connectez-vous, puis réactivez-le. IbexWall ne lève jamais la protection de lui-même : un faux portail ne peut donc pas affaiblir votre ordinateur.

## Vos propres serveurs DNS et ceux des entreprises

Choisissez **Utiliser mes propres serveurs plutôt qu'un fournisseur** pour utiliser votre routeur, le serveur de votre entreprise ou celui de votre VPN. Indiquez le premier serveur sous forme d'adresse IP, un second facultatif, et la façon de le joindre : chiffré (DNS sur TLS, avec le nom figurant sur son certificat) ou, pour un serveur de votre propre réseau, sans chiffrement. IbexWall refuse le DNS non chiffré vers une adresse publique et vous avertit quand un serveur local reçoit des requêtes non chiffrées.

Pour le **DNS partagé** (split DNS), listez les domaines internes (par exemple ceux de votre entreprise) et le serveur qui y répond. Ces noms vont vers ce serveur ; tout le reste utilise les serveurs ci-dessus.

Si votre réseau propose ses propres serveurs DNS, l'écran les liste et n'en fait rien tant que vous n'en choisissez pas un.

## Un dnscrypt-proxy existant

Si vos requêtes quittent déjà l'ordinateur chiffrées via dnscrypt-proxy, IbexWall le reconnaît d'après sa configuration et d'après systemd, le dit et n'y touche pas. S'il fonctionne mais que votre système ne l'utilise pas, IbexWall vous le signale et ne propose rien.

## Vérifier que cela fonctionne

L'écran affiche des compteurs depuis le démarrage du résolveur : domaines bloqués par la liste, tentatives d'accès à d'autres serveurs DoH, requêtes transmises chiffrées et échecs en amont. Il n'enregistre que des nombres, jamais les domaines que vous consultez. `resolvectl status` indique quel serveur votre système utilise ; avec NetworkManager seul, `/etc/resolv.conf` liste `127.0.0.153`.

Si le résolveur s'arrête, il redémarre. Après trois échecs en 60 secondes, un mécanisme de secours retire l'application forcée et rétablit le résolveur du système, pour que vous gardiez la résolution de noms. Une modification non confirmée à temps est aussi annulée.

## Le désactiver

Annulez depuis l'[Historique](/fr/concepts/plans-and-rollback/) la modification qui l'a activé. Cela supprime les fichiers ajoutés par IbexWall et rétablit le résolveur du système. L'interrupteur en haut de l'écran active ou désactive le plugin DNS sécurisé lui-même ; annulez d'abord la modification, pour que le système soit remis en état avant l'arrêt du plugin.
