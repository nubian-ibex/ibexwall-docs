---
title: "System snapshots"
description: "Have snapper take a snapshot of the system around the changes that carry risk."
sidebar:
  order: 9
---

:::note
Comes with the release after 0.5.1.
:::

IbexWall can undo its own changes, but that needs a machine that still starts. If you use [snapper](http://snapper.io/), IbexWall can ask it for a snapshot of the system before a change that carries risk, and another after it. This is off until you turn it on.

## What you need

- snapper installed, with a configuration named `root` that covers `/`. It usually needs a Btrfs or LVM thin root file system.
- IbexWall does not set snapper up. Follow your distribution's guide, for example `snapper -c root create-config /` on a suitable Btrfs system.

## Turning it on

In the app, open **Settings** and use **System snapshots**. Where snapshots cannot be taken, the screen says why and the switch stays off. On the command line:

```sh
ibexctl snapshots status
ibexctl snapshots on
```

## Which changes

Changes marked with risk: those that touch the network, sign-in or the boot, and those that need a restart to be undone. The review says that a snapshot comes first. Other changes take no snapshot. When a review holds several changes, those that take a snapshot are applied first, so the snapshot comes before all of them.

## What happens

1. IbexWall saves its [settings file](/guides/settings-file/) to `/etc/ibexwall/state-export.json`, so the snapshot carries what you had chosen.
2. snapper takes the first snapshot. **If that fails, nothing is changed** and the reason is shown.
3. The change is applied.
4. snapper takes the second snapshot, linked to the first. If this one fails, the change stays in place and you are told.

**History** shows the snapshot numbers. Both snapshots use snapper's `number` cleanup, so your snapper limits decide how long they are kept, and `snapper list` shows them with the IbexWall transaction in their user data.

If snapper stops working and you need to apply a change, turn system snapshots off.

## Restoring

IbexWall never restores or deletes a snapshot: use snapper, following its documentation and your distribution's. A restore affects everything in the snapshot, not only what IbexWall changed. For undoing only IbexWall's changes, use **History** or a [restore point](/concepts/plans-and-rollback/).

## Timeshift

IbexWall does not drive Timeshift. If you use it, take a snapshot by hand before a change you are unsure about.
