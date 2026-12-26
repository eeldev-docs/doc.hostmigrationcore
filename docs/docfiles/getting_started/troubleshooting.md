---
sidebar_position: 6
title: Troubleshooting
---

# Troubleshooting

Start here:

1. Find `Host migration enabled, adapter ...` in the log. It shows which adapter is active. With Steam or EOS it should
   not be the Null adapter.
2. Turn on the [debug overlay](testing#debug-overlay). Every machine should show the same epoch, host and successors,
   and each client a recent snapshot.
3. Search the log for `LogHostMigration`. The most common warnings and errors are listed below.

## Common problems

| Problem | What to check |
|---|---|
| Players end up in the main menu when the host leaves | A [session plugin](../features/session-plugins) destroys the session, or the host left with a plain `open`, which [ends the match](../features/map-changes#ending-the-match). |
| Players who join later connect to the old host | The adapter is Null although you use Steam or EOS, or **Manage Lobby Ownership** is off. See [Join Session works after a migration](../features/steam#join-session-works-after-a-migration). |
| The match comes back without your data | The actor has no **Host Migration Id**, or the variable, or a struct member inside it, is not **SaveGame**. See [What gets saved](../features/what-gets-saved). |
| Timers start over, or health is back at its start value | BeginPlay runs after the restore. Start timers in **On Host Migration Resumed** and check **Was Actor Restored**. See [Order against BeginPlay](../blueprint/events#order-against-beginplay). |
| Scores reset after a seamless travel | Your PlayerState does not copy its variables. See [Keep PlayerState data through seamless travel](../features/map-changes#keep-playerstate-data-through-seamless-travel). |
| Actors exist twice on the new host | The game spawns them again. See [Actors the game spawns at runtime](../features/game-ready#actors-the-game-spawns-at-runtime). |
| The state comes back, then the match starts over | The game sets up the match after the map has loaded. See [Games that set up the match later](../features/game-ready). |

## Log messages

### Setup

| Message | What to do |
|---|---|
| `The game net driver is ... but the host migration adapter is Null` | Set **Adapter Class** to the adapter named in the message. |
| `DefaultPlatformService is Crossplay but the host migration adapter is Null` | Set **Adapter Class** to the Crossplay adapter. |
| `Steam adapter: in a networked match but no Steam lobby is known` | Join the match through a Steam lobby session, or call **Set Steam Lobby**. |
| `... adapter: no lobby set, cannot announce host` | The adapter knows no lobby. Join through a lobby, or call **Set Steam Lobby** or **Set EOS Lobby**. |
| `SetSteamLobby: Steam adapter is not active`, `SetEOSLobby: EOS adapter is not active` | Another adapter is active. Check **Adapter Class**. |
| `... adapter: could not join lobby ... again` | The player dropped out of the lobby and could not get back. The lobby is gone once every member has left. On EOS it also has to allow **Join By Id**, see [EOS](../features/eos#the-lobby). |
| `EOS adapter: ...; trying again in ... s` | A lobby update failed, for example with *too many requests*. The adapter retries by itself. |
| `EOS adapter: promoting the host to lobby owner failed` | **Join Session** may still lead to the previous lobby owner. **Find Host In Lobby** returns the current host. |

### Not migrating

| Message | What it means |
|---|---|
| `Host lost (...) but no snapshot/successors yet; not migrating` | The client had nothing to migrate with: it had just joined, it never got a snapshot because it is over **Max Snapshot Bytes**, or no player is allowed to host. |
| `Host lost but our snapshot is for ..., not ...; not migrating` | The host was lost right after a map change, before the first snapshot of the new map arrived. |
| `Connection lost (...) during a map change; not migrating` | Expected. Nothing migrates while the map changes, see [ServerTravel](../features/map-changes#servertravel). |
| `Host migration failed: ...` | See the reasons under [When a migration fails](../features/lost-connection#when-a-migration-fails). |

### Saving and restoring

| Message | What to do |
|---|---|
| `Snapshot is ... bytes, over MaxSnapshotBytes (...)` | Save less, or raise **Max Snapshot Bytes**. See [Size limit](../features/snapshot-traffic#size-limit). |
| `Host Migration Id ... is used by both ... and ...` | Two actors carry the same id, for example two level instances loaded at the same place. Only one of them is saved. |
| `Could not spawn ...`, `Could not load ... class ...` | The class cannot be created on the new host. Check that it is in the packaged build. |
| `... class ... not found` | A component or item class from the snapshot is missing in this build. |
| `Could not reattach ...` | The parent on the new host has no component with that name. |
| `Notify Game Ready was not called within ...; restoring anyway` | Call **Notify Game Ready** on every match start, or raise **Game Ready Timeout**. |

### Connecting and hosting

| Message | What it means |
|---|---|
| `Connecting to ... timed out after ...`, `Could not connect to ... after ... attempts` | This client cannot reach the announced address. Check the net driver ([Steam](../features/steam#setup), [EOS](../features/eos#setup)). With Null, check the firewall and **Listen Port**. |
| `Handover stalled for ...` | A client stopped receiving the last snapshot and may continue from an older one. A low **Max Snapshot Bytes Per Second Per Client** makes a handover slower. |
| `This host seems to have lost its connection: ...` | This machine went offline. Tell the player in **On Host Connection Lost**. |
| `Split brain: yielding to ...` | Two hosts came up, and this one moves its players to the other. See [Two hosts at once](../features/lost-connection#two-hosts-at-once). |
| `Ignoring the host announcement of ...` | The message says why. See [Who can announce a host](../features/lost-connection#who-can-announce-a-host). |
| `Move Party To Host: only the host can ...`, `Kick Player: only the host can ...` | Call it on the host. **Move Party To Host** also needs that no migration is running. |
| `No usable snapshot in slot ...` | The slot is empty or cannot be read. See [Saved snapshots](../features/saved-snapshots). |
| `Host From Saved Snapshot: leave the current match first` | Leave a match with other players before you resume a saved one. |
