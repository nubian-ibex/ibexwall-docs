---
title: "The settings file"
description: "Save IbexWall's own settings to a file, keep it in a backup, and bring them back."
sidebar:
  order: 8
---

IbexWall can save its own settings to one readable JSON file, for a backup, a reinstall or a second computer. Importing a file never changes the computer: it writes IbexWall's settings, and you then review and apply on each screen, as for any change.

## What is in the file

- The settings you chose, and those of the active profile.
- Which plugins are on.
- The names of your restore points. They are there for you to read: the snapshots behind them stay on the computer that made them, and an import does not create restore points.
- A digest, so a truncated or edited file is refused.

The file holds no tokens, no key material, no history and no snapshots. An organization's policy and its locks are never part of it.

## In the app

Open **Settings** and find **Settings file** (from 0.5.1).

- **Save to a file** writes `ibexwall-state-DATE.json` in your home folder, readable only by you, and shows the path. It never overwrites an earlier file.
- **Choose a file to import** shows what the file would change. Nothing is written until you choose **Import**. Your desktop may ask for an administrator password.

## On the command line

Available from 0.5.0; before 0.5.1 the list shown before importing left some differences out:

```sh
ibexctl export ibexwall-state.json
ibexctl import ibexwall-state.json --dry-run
ibexctl import ibexwall-state.json
```

`import` always shows what differs first and then asks before writing. `--yes` skips the question.

## What an import writes

The import replaces your settings and the profile settings with those in the file, so a setting the file does not have goes away. The list shown before importing includes it.

A setting your organization locks keeps the value this computer has, and the list names it. A file that carries an organization policy is refused, and so is one that names a plugin this version of IbexWall does not have.
