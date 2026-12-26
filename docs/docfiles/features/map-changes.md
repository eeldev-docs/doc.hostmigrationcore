---
sidebar_position: 4
title: Map changes and leaving
---

# Map changes and leaving

## ServerTravel

ServerTravel, seamless or not, works as usual. After the change, the new map's state streams to clients from scratch,
starting with a full snapshot.

- **During a map change** (from the host's travel until the new map is loaded), a lost connection does not start a
  migration, because the state is being replaced right then. If the host dies exactly then, Unreal's normal disconnect
  handling applies.
- **A client that cannot follow a non-seamless travel** while the host is still in the session rejoins the host on its
  new map (state `RejoiningHost`) instead of being dropped. This happens on EOS, where the host closes its P2P socket
  when it loads the new map. See [EOS](eos#map-changes).
- **A snapshot is only used on the map it was taken on.** Right after a seamless travel, before the first snapshot of
  the new map has arrived, losing the host is not migrated either.
- **Players who stepped away** keep their PlayerState data across map changes. Their pawn belonged to the old map, so
  they get a new one.
- Players moving with a seamless travel are not treated as leaving.
- Seamless travel keeps PlayerState data only through your PlayerState's `CopyProperties`, as usual in Unreal. See
  below.

### Keep PlayerState data through seamless travel

On a seamless travel, Unreal gives every connected player, the host included, a **new PlayerState** on the new map.
It then copies the old one over with `CopyProperties`. The base class copies only its own fields (name, score, unique
id and so on). **Any variable you added to your PlayerState is reset to its default** unless you copy it yourself.

This is standard Unreal behaviour, and the plugin does not change it. But it can look like a migration problem:

- **Players who stepped away** before the travel keep all their `SaveGame` PlayerState data. The plugin stores them
  and restores them when they come back.
- **Connected players** keep only what `CopyProperties` copies.
- **A migration after the travel** saves whatever the PlayerStates hold at that moment. It carries over values that
  were already reset.

So after a seamless travel, a player who left and came back can have more points than the players who stayed.

**C++:** override `CopyProperties` and copy every field you want to keep:

```cpp
// MyPlayerState.h
virtual void CopyProperties(APlayerState* PlayerState) override;

// MyPlayerState.cpp
void AMyPlayerState::CopyProperties(APlayerState* PlayerState)
{
	Super::CopyProperties(PlayerState);
	if (AMyPlayerState* NewPlayerState = Cast<AMyPlayerState>(PlayerState))
	{
		NewPlayerState->Points = Points;
	}
}
```

**Blueprint:** in your PlayerState Blueprint, implement the **Event Copy Properties** event. Cast its `New Player
State` to your class and set your variables on it.

A non-seamless travel reconnects everyone, so PlayerState data is not carried over at all there, with or without the
plugin. Keep data that must survive it somewhere else, such as the GameInstance or a save game.

## Leaving the match

Use **Leave Session** (with the map to go to) instead of a plain `open <map>`:

| Who | What happens |
|---|---|
| Host | Hands the match over (graceful migration) before travelling. The others play on. |
| Client | Just leaves. The host keeps the player's state for a rejoin. |

During the grace period after a migration, the host finishes the migration first and then hands over.

## Ending the match

To end the match for everyone, call **End Match** (Travel URL, Reason) on the host, for example after the last round.

- The clients fire **On Match Ended By Host** (Reason) and leave through Unreal's normal disconnect handling. They do
  not migrate. To show your own end screen, travel or set up your UI in that event.
- The host waits until the clients have left, at most 2 seconds, and then travels to **Travel URL**, or to the Game
  Default Map when that is empty.
- **Was Match Ended By Host** is true on a client afterwards, so your error handling can tell this from a lost
  connection.
- On a client, **End Match** does the same as **Leave Session**. So does a host with no other players.

| How the host leaves | What the clients do |
|---|---|
| **Leave Session** or **Quit Game** (subsystem) | Migrate and play on. |
| **End Match** | Leave. |
| A plain `open` or `disconnect` | Leave, with an empty reason. The message goes out right before the connection closes, and a client that misses it migrates. Use **End Match** when it matters. |
| Crash, or the engine's **Quit Game** | Migrate after the timeout. |

Turn off **End Match On Host Travel** if the clients should migrate after a plain `open` too.

## Quitting the game

| How the host quits | What happens |
|---|---|
| Closes the window (X, Alt+F4) | Hands the match over, then quits once the clients have the final snapshot (see [Graceful handover timing](#graceful-handover-timing)). The window hides at once. Turn off with `bHandOverOnWindowClose`. |
| **Quit Game** node of the subsystem | Same: hands over, then quits. |
| The engine's **Quit Game** node or the `quit` command | Exits at once. The others treat it as a crash and migrate after the timeout, losing progress since the last snapshot. |

Use the subsystem's **Quit Game** for your quit button. Window-close handling works in packaged and standalone
games, not in PIE. If your game already handles the window close (e.g. an "are you sure?" prompt bound to
`OnWindowCloseRequested`), it is asked first.

### Graceful handover timing

The subsystem's **Leave Session** and **Quit Game** nodes take one final snapshot when the handover starts and send
that same snapshot to every client. The host leaves once each client has acknowledged it and has no chunks left to
receive, or has left the match.

- **No fixed time limit.** A large world on a slow connection makes the host wait longer. A client that has not
  received a chunk for 10 seconds stops holding the host back. With a
  [snapshot traffic cap](snapshot-traffic#tuning), that time grows by **Chunk Size** divided by the cap.
- **Calling it again does nothing.** A second **Leave Session**, **Quit Game** or window close while a handover is
  running is ignored. So is leaving the session while the window is being closed.
- A client that stalled, or an oversized full snapshot, can still leave a client with an older snapshot when the
  host exits.

**Begin Graceful Migration** is the lower-level version for the host: it sends a final snapshot and tells everyone to
migrate. Leave about a second later, so the messages get out.

![Begin Graceful Migration on the Host Migration subsystem, then a 1 second Delay, then Open Level](../../../static/img/blueprints/LeaveAsHost.png)

## Moving your players to another match

**Move Party To Host** (Host Address) on the host takes the whole group into another match. Call it on the host while no
migration runs.

- The clients go to `Reconnecting` and connect to the address. A client that cannot connect ends up in `Failed`.
- The host waits until they have left, at most 1.5 s, and then connects to the same address.
- Their state does not go with them. In the other match they join like any other player.
- The players are still in the old lobby. Have them join the new host's lobby once they have arrived, so that
  migrations work there. See [Steam](steam#the-lobby) and [EOS](eos#the-lobby).
