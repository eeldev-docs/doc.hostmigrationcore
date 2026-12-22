---
sidebar_position: 1
title: Blueprint Overview
---

# Blueprint Overview

Everything you need for host migration works without C++.

## State

Tick **SaveGame** on Blueprint variables (variable details → Advanced → **SaveGame**). They travel like
`UPROPERTY(SaveGame)` in C++, on actors and components alike, including object references to other migrated actors.

Add the **Host Migration Id** component to every actor that should survive.

## Subsystem

Get it with **Get HostMigrationSubsystem** (it's a GameInstance subsystem).

| Node | What it does |
|---|---|
| **Leave Session** | Leave the match. On the host, hands it over first. |
| **End Match** (Travel URL, Reason) | Host: end the match for everyone and travel. The clients leave without migrating. See [Ending the match](../features/map-changes#ending-the-match). |
| **Quit Game** | Quit the game. On the host, hands it over first. Use instead of the engine's Quit Game. |
| **Begin Graceful Migration** | Host: send a final snapshot and tell everyone to migrate now. |
| **Get State** | Current [state](#states). |
| **Is Migrating** | True during an active migration or while a graceful handover is pending. In the latter case, **Get State** can still return `Running`. |
| **Is Local Host** | True on the machine that hosts. |
| **Get Epoch** | Increases with each migration. |
| **Get Status Text** | Localized status line for UI. |
| **Get Num Players Awaited** | Players the new host is still waiting for. |
| **Get Host Id** | Player id of the current host. |
| **Get Host Address** | Address of the current host. |
| **Find Host In Lobby** (out Host Address, Epoch) | For players not connected yet: where the current host is. Call this node on the execution path and branch on its return value before using the outputs. |
| **Set Local Player Can Host** | Whether this player may become the next host. Kept until the game closes, and can be set before joining a match. See [Choosing the successor](../features/lost-connection#choosing-the-successor). |
| **Can Local Player Host** | The value set with **Set Local Player Can Host**. |
| **Get Num Inactive Players** | Host: players whose state is kept for a rejoin. |
| **Get Snapshot Stats** | Host: snapshot sizes and traffic. |
| **Notify Game Ready** | With **Wait For Game Ready**: the game has set up the match, the new host can restore. See [Games that set up the match later](../features/game-ready). |
| **Is Restore Pending** | New host: the map is loaded but the saved state is not restored yet. |
| **Was Actor Restored** (Actor) | New host: this actor has been restored from the snapshot. Check it in BeginPlay before you set start values. See [Order against BeginPlay](events#order-against-beginplay). |
| **Kick Player** (Player Controller, Reason) | Host: remove a player. The client does not rejoin or migrate. See [Kicked players](../features/players-coming-back#kicked-players). |
| **Was Removed By Host** | Client: this machine was kicked from the match. |
| **Was Match Ended By Host** | Client: the host ended the match for everyone. |
| **Is Migration Network Failure** (Failure Type) | True when a network failure starts or belongs to a migration. See [Session plugins](../features/session-plugins). |
| **To Restored World Time** (Saved World Time) | New host: converts a world time saved on the old host to this world's clock. See [World time](../features/what-gets-saved#world-time). |
| **Get Migrated World Time Offset** | New host: the difference between the old and the new world clock. |
| **Get Last Failure Reason** | Why the last migration failed, as a short English text for logs. See [When a migration fails](../features/lost-connection#when-a-migration-fails). |
| **Set Reconnect URL Options** (Options) | Client: URL options to send when reconnecting to a new host, e.g. `?Team=2`. Replaces **Reconnect URL Options** from the settings. See [Connecting to the new host](../features/lost-connection#connecting-to-the-new-host). |
| **Move Party To Host** (Host Address) | Host: move every client to the host at this address, then follow them. Use it to bring your players into another match. A client that cannot connect ends up in Failed. The players stay in the old lobby: have them join the new host's lobby once they arrive, so migrations work there (see [EOS](../features/eos) and [Steam](../features/steam)). |

![Move Party To Host on the Host Migration subsystem, called only when Is Local Host is true](../../../static/img/blueprints/MovePartyToHost.png)

The subsystem also exposes **Save Snapshot To Slot**, **Does Saved Snapshot Exist**, **Host From Saved Snapshot**,
and **Delete Saved Snapshot**. See [Saved snapshots](../features/saved-snapshots) for return values and an example
menu flow.

## Subsystem events

| Event | When |
|---|---|
| **On State Changed** (Old State, New State) | Every state change, on every machine. |
| **On Player Restored** (Player Controller) | Host: a returning player got their state back. |
| **On Host Changed** (Host Id, Host Address, Is Local Host, Epoch) | The session has a new host. Use it to update lobby data or rich presence. |
| **On Host Connection Lost** (Reason) | Host: this machine seems to have lost its own connection. Steam or EOS reports it logged off, or at least two clients and all of them timed out within 5 seconds. The clients migrate without it; show a message or return to the menu. |
| **On Snapshot Too Large** (Snapshot Bytes, Max Snapshot Bytes) | Host: a full snapshot went over **Max Snapshot Bytes** and is not sent. See [Snapshot traffic](../features/snapshot-traffic#size-limit). |
| **On Removed By Host** (Reason) | Client: the host kicked this player. |
| **On Match Ended By Host** (Reason) | Client: the host ended the match for everyone. The reason is empty when the host left with a plain `open`. |
| **On Migration Failed** (Reason) | A migration could not be completed. With **Travel On Failure** off, handle it here. See [When a migration fails](../features/lost-connection#when-a-migration-fails). |

Bind them in your **GameInstance** (Event Init). A migration loads the map again, which destroys actors and widgets
together with the events bound in them.

![GameInstance Event Init binding On State Changed, On Host Changed and On Player Restored, each printing what happened](../../../static/img/blueprints/BP_MigrationGameInstance_EventGraph.png)

## Library nodes

| Node | What it does |
|---|---|
| **Get Migration Id** | The id that identifies an actor across migrations. |
| **Find Actor By Migration Id** | The actor that carries an id now. |
| **Is Host Migration In Progress** | Same as Is Migrating, from any world context. |
| **Is Migration Host** | True on the machine that hosts. |
| **Is Host Migration Network Failure** (Failure Type) | Same as Is Migration Network Failure, from any world context. |
| **Unique Net Id To String** | The string form used for player ids. |
| **Set Debug Overlay Visible** | Shows or hides the [debug overlay](../getting_started/testing#debug-overlay). |
| **Save Timer** | Capture the active state, remaining time and rate of a timer. Supply whether it loops. |
| **Get Saved Timer Remaining** | Get the captured remaining time in seconds. |
| **Is Saved Timer Active** | Check whether the timer was active when captured. |

See [Restoring timers](../features/what-gets-saved#restoring-timers) for a Blueprint example.

## Steam

**Get Steam Lobby** returns the lobby in use, or an empty string if there is none or the Steam adapter is not active.
**Set Steam Lobby** overrides the detected lobby. Both work from any Blueprint. See [Steam](../features/steam).

## EOS

**Get EOS Lobby** returns the lobby in use, or an empty string if there is none or the EOS adapter is not active.
**Set EOS Lobby** overrides the detected lobby. Both work from any Blueprint. See [EOS](../features/eos).

## States

`EHostMigrationState`, returned by **Get State** and passed to **On State Changed**.

| State | Meaning |
|---|---|
| `Running` | Normal play. |
| `Electing` | The host was lost; picking a successor. |
| `BecomingHost` | This machine is the successor and is loading the map. |
| `WaitingForHost` | Waiting for the successor to announce itself. |
| `Reconnecting` | Connecting to the new host. |
| `GracePeriod` | New host: waiting for previous players. |
| `RejoiningHost` | Connection dropped but the host is still in the session; reconnecting to it. |
| `Failed` | The migration did not succeed. |
