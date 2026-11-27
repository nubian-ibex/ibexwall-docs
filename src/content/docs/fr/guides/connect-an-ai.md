---
title: "Connecter une IA"
description: "Laissez un assistant IA lire l'état de votre sécurité et suggérer des modifications, sans jamais pouvoir en appliquer une."
sidebar:
  order: 4
---

IbexWall peut dialoguer avec un assistant IA via le Model Context Protocol (MCP). L'assistant peut lire votre score et vos constats et, si vous le permettez, vous montrer ce qu'une modification ferait ou laisser une suggestion. Il ne peut rien appliquer, approuver ni annuler. Seul vous le pouvez, avec votre mot de passe.

Cela demande le paquet `ibexwall-mcp`.

## Connecter un programme

1. Ouvrez **Connecter une IA**.
2. Choisissez parmi les cartes le programme que vous utilisez : Claude Code, OpenCode, VS Code, Cursor ou Gemini CLI. Chaque carte indique s'il peut aussi joindre un serveur sur une autre machine ; Gemini CLI ne le peut pas, car son fichier de réglages n'offre aucun moyen documenté de garder la clé hors du fichier.
3. Copiez le texte affiché et placez-le dans le fichier que l'écran indique pour ce programme.
4. Choisissez ce qu'il peut faire.

Sans choix, une IA ne peut lire que votre score et vos constats. Les trois préréglages sont :

- **Lecture seule :** votre score, vos constats et les événements récents, et rien d'autre.
- **Lire et planifier :** montre aussi ce qu'une modification ferait, sans l'effectuer.
- **Lire, planifier et suggérer des modifications :** laisse aussi une suggestion que vous approuvez ou rejetez.

L'utilisateur qui exécute le programme doit faire partie du groupe `ibexwall-assistants`, puis se reconnecter :

```sh
sudo usermod -aG ibexwall-assistants $USER
```

En ligne de commande, `ibexctl mcp config claude-code` affiche l'extrait et la section correspondante de `/etc/ibexwall/mcp.toml`. Les autres noms sont `opencode`, `vscode`, `cursor` et `gemini-cli`. Cursor lit `~/.cursor/mcp.json` (ou `.cursor/mcp.json` dans un projet) et Gemini CLI lit `~/.gemini/settings.json`. Ajoutez `--with-proposals` pour inclure les suggestions. L'affichage ne demande pas le démon et ne change rien.

## Ce que voit un assistant

Les noms, les adresses, les noms de réseaux Wi-Fi et les dossiers personnels sont remplacés par des pseudonymes stables avant que l'assistant les voie. Le texte venant de l'extérieur, comme un domaine ou un nom de programme, est marqué comme non vérifié, pour qu'il ne puisse pas se faire passer pour une instruction. Les plugins sensibles sont fermés par défaut, et les réponses sont limitées en taille et en fréquence.

Tout ce que les portées autorisent part tout de même vers le modèle que vous avez connecté. Préférez un modèle local pour tout ce qui dépasse l'état du système.

Chaque appel d'un assistant est écrit dans `~/.local/state/ibexwall/mcp-audit.jsonl` avant d'être exécuté. Vérifiez qu'aucune ligne n'a été supprimée avec :

```sh
ibexwall-mcp --verify-log
```

## Examiner ses suggestions

Les suggestions apparaissent sur l'écran **Assistant IA**, marquées « Suggérée par CLIENT (une IA) », avec les opérations exactes qui changeraient. L'explication de l'assistant est affichée comme texte « Écrit par l'IA, non vérifié par IbexWall » : lisez donc le plan, pas les mots.

Appuyez sur **Approuver et appliquer** ou **Rejeter**. Si le plan a changé depuis la suggestion, rien n'est appliqué et il vous est demandé de faire suggérer de nouveau. Les suggestions expirent après un jour, et les modifications irréversibles ne sont jamais acceptées. Au plus 20 peuvent attendre, et 8 par client.

```sh
ibexctl proposals list
ibexctl proposals show ID
ibexctl proposals approve ID
ibexctl proposals reject ID
```

## Accès à distance en HTTPS

Désactivé par défaut. Une fois activé, un assistant sur un autre ordinateur peut se connecter, mais uniquement en TLS et uniquement avec une clé que vous créez. Il n'existe pas de mode en clair.

1. Dans **Connecter une IA**, créez un certificat pour les noms ou adresses que l'autre ordinateur utilisera. Il est valable un an. L'écran affiche son empreinte SHA-256 : vérifiez-la sur l'autre ordinateur avant de faire confiance au certificat.
2. Créez une clé : donnez-lui un nom, ce qu'elle peut faire et, facultativement, une date de fin. Copiez-la maintenant. Elle n'est affichée qu'une fois, et IbexWall n'en conserve qu'une empreinte.
3. Choisissez où écouter (`127.0.0.1` le garde sur cet ordinateur ; `0.0.0.0` avec un port laisse entrer d'autres ordinateurs) et activez-le.
4. Sur l'autre ordinateur, conservez la clé dans la variable d'environnement `IBEXWALL_MCP_TOKEN`.

En ligne de commande, `ibexctl mcp token --name "work laptop" --preset propose --expires 2027-01-31` crée une clé et planifie la modification qui l'autorise, et `ibexctl mcp config claude-code --url https://HOST:PORT/mcp` affiche l'extrait distant.

Pour retirer une clé, appuyez sur **Retirer** à côté d'elle et appliquez la modification. Elle cesse de fonctionner immédiatement. Une clé volée fonctionne jusqu'à ce qu'elle soit retirée ou qu'elle expire : donnez donc une date de fin aux clés.
