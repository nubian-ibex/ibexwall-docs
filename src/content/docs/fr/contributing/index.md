---
title: "Contribuer"
description: "Comment compiler, tester et envoyer des modifications à IbexWall."
sidebar:
  order: 1
---

IbexWall s'exécute en root sur les ordinateurs des gens, les modifications doivent donc satisfaire une exigence élevée : la sécurité et la possibilité d'annuler passent avant les fonctionnalités et la vitesse. Cette page traite du côté pratique. Le code se trouve sur [github.com/nubian-ibex/ibexwall](https://github.com/nubian-ibex/ibexwall). Pour ajouter une langue, voir [Traduire](/fr/contributing/translating/).

## La machine hôte n'est jamais modifiée

C'est la première règle. En développement, n'appliquez jamais nftables, sysctl, des réglages DNS, des unités systemd ou eBPF sur votre propre machine, et n'utilisez pas `sudo` dans les scripts. Le comportement du système est testé de deux façons sûres :

- dans des machines virtuelles, avec `cargo xtask vm-test` ;
- avec `IBEXWALL_ROOT`, qui fait pointer IbexWall vers un répertoire au lieu de `/`, avec les implémentations factices du système dans `ibexwall-sys`.

Les seuls éléments qu'IbexWall écrit sont les siens : `table inet ibexwall` et les fichiers dont le nom contient `ibexwall`. Les plugins proposent et le cœur exécute : tout nouvel effet sur le système demande donc une opération typée, une déclaration dans le manifeste du plugin, une opération inverse et des tests. Aucun appel au shell.

## Mise en place

- Rust avec la chaîne d'outils figée dans `rust-toolchain.toml`.
- `cargo install cargo-nextest cargo-deny`.
- `pnpm` pour l'interface dans `ui/`.
- Pour les tests en machines virtuelles : `qemu-system-x86_64`, `qemu-img`, `genisoimage`, `curl` et `/dev/kvm`.

## Compiler et tester

```sh
cargo fmt --all
cargo clippy --workspace --all-targets -- -D warnings
cargo nextest run --workspace
cargo deny check
cargo xtask schemas --check
```

Si vous modifiez un type dans `ibexwall-proto`, exécutez `cargo xtask schemas` et validez le `spec/` régénéré dans le même commit.

Pour l'interface :

```sh
pnpm -C ui test
pnpm -C ui lint
pnpm -C ui e2e
```

## Essayer l'application sans toucher à votre système

`scripts/dev-sandbox.sh` ouvre l'application de bureau face à un démon isolé qui utilise `IBEXWALL_ROOT` : aucune politique polkit, aucune unité ni aucune règle nftables n'est installée sur votre machine. Compilez d'abord le frontend et les binaires ; le commentaire en tête du script liste les commandes. Le démon du bac à sable n'autorise que l'utilisateur courant et s'arrête, avec ses plugins, à la fermeture de la fenêtre.

## La matrice de machines virtuelles

Les machines virtuelles exécutent la réalité : systemd, polkit et activation par socket.

```sh
cargo xtask vm-test --distro fedora --phase f1
```

Les distributions sont `fedora`, `ubuntu-24.04`, `ubuntu-26.04`, `debian` et `arch`. Les images sont les images cloud officielles, vérifiées à l'aide de leurs sommes de contrôle et mises en cache sous `~/.cache/ibexwall/vm/`. La phase d'empaquetage, `--phase f10`, construit les paquets, les installe, fait de vraies modifications, met à niveau, désinstalle et vérifie qu'il ne reste rien.

## Commits et signature

- Utilisez les Conventional Commits (`feat:`, `fix:`, `docs:`, `ci:`), avec le sujet à l'impératif.
- Chaque commit demande une signature DCO : `git commit -s`. La ligne de signature doit correspondre à l'auteur du commit. Il n'y a pas de CLA.
- Une modification logique par commit. Séparez les refactorisations des changements de comportement.
- Les tests accompagnent la modification : tests unitaires pour la logique, tests en machine virtuelle ou avec implémentations factices pour tout ce qui touche au système, et tests de chaos pour le réseau ou le DNS.
- Chaque chaîne d'interface est livrée avec le texte en anglais et en portugais (Brésil) dans le même commit.
- Toute nouvelle dépendance doit être justifiée, et sa licence doit respecter `deny.toml`.

## Signaler un problème de sécurité

N'ouvrez pas de ticket public. Utilisez [GitHub Security Advisories](https://github.com/nubian-ibex/ibexwall/security/advisories/new).
