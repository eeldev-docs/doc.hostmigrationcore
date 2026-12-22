---
sidebar_position: 8
title: Snapshot traffic
---

# Snapshot traffic

Snapshots are compressed and sent in chunks over reliable RPCs.

## Delta snapshots

Each snapshot gets a sequence number. A client that has the previous one only gets a **delta**: the records (an actor,
a player, the globals) that changed, plus removals. New clients get a full snapshot. An unchanged world sends nothing,
and a host without other players builds no snapshots.

Every delta carries a hash of the complete state. If a client's rebuilt snapshot does not match, or a delta does not
follow the snapshot it has, the client asks the host for a full snapshot. This happens by itself, at most once every
2 seconds.

The host remembers the last 8 states. A client that fell a few sequences behind (a slow connection, a large transfer)
gets a delta from the state it holds instead of a new full snapshot. When a delta would be larger than the full
snapshot, the host sends the full one.

Measured with 4 players, 300 static props and gameplay going on:

| | Size |
|---|---|
| Full snapshot | 27 KB |
| Delta | about 0.9 KB |
| Host traffic with deltas | about 4 KB/s |
| Host traffic without deltas | about 40 KB/s |

## Tuning

- **Snapshot Interval:** lower means less progress lost on a crash, but more traffic.
- **Use Delta Snapshots:** turn off to always send full snapshots.
- **Chunk Size:** compressed bytes per RPC. Lower values hold up other RPCs of the PlayerController for a shorter time.
- **Max Snapshot Bytes Per Second Per Client:** caps the snapshot traffic to each client. 0 (the default) means no
  limit, with one chunk per frame. A low cap can delay a graceful handover or leave clients with an older
  snapshot. See [Graceful handover timing](map-changes#graceful-handover-timing).
- **Get Snapshot Stats** (host) returns the size of the last full snapshot, last delta size, changed records, bytes per second and counts of
  fulls, deltas and resyncs. A summary is logged every 30 s.
- Only mark what must survive as SaveGame. Large records that change often (big inventories) are resent whole every
  time they change.

![Print Snapshot Stats: on the host, Get Snapshot Stats is broken into its fields and printed with Format Text](../../../static/img/blueprints/BP_SnapshotStatsController_EventGraph.png)

## Size limit

A full snapshot larger than **Max Snapshot Bytes** (compressed, default 512 KB) is not sent.

- An existing client can still get a delta when deltas are enabled, the client's baseline is in the host's
  history, and the delta fits within the transfer limits.
- New clients and clients that need a full resync cannot get a current snapshot while the full snapshot is
  over the limit. A new client without any snapshot cannot take part in a migration.
- The host checks this limit when it builds a full payload. On the first over-limit result it logs an error
  and fires **On Snapshot Too Large** (Snapshot Bytes, Max Snapshot Bytes). A later full payload under the
  limit clears the flag. **Get Snapshot Stats** reports it as **Over Size Limit**, and the
  [debug overlay](../getting_started/testing#debug-overlay) shows it in red.

Clients ignore anything above twice **Max Snapshot Bytes** compressed (or 32 times that uncompressed, at most 64 MB),
and the host does not send deltas that large. The host also refuses to queue a full snapshot or delta that is empty
or whose chunk count is out of range.

Clients apply deltas in place and only hash the records that changed, so a small delta stays cheap on a large
snapshot.

## What clients can see

Every client holds the whole snapshot, so a modified client can read everything you save. That includes things it would
not normally be told, such as another player's cards. Do not mark such secrets as SaveGame, or encrypt them yourself.

With the Null adapter, the successor list also holds the players' IP addresses. The Steam and EOS adapters do not send
them.

## Testing resyncs

`HostMigration.Debug.DropEveryNthDelta N` on a client drops every Nth delta, to see the resync at work.
