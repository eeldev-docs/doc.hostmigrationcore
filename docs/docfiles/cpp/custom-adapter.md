---
sidebar_position: 3
title: Custom Adapter
---

# Custom Adapter

Everything platform specific sits behind `UHostMigrationSessionAdapter`. Subclass it (or `UHostMigrationAdapter_Null`
for the LAN fallbacks) and pick your class in **Project Settings → Plugins → Host Migration → Adapter Class**.

An adapter answers three questions:

1. Is a player still in the session (presence)?
2. How does a host announce itself so the others can find it?
3. What is this machine's address?

| Function | Purpose |
|---|---|
| `GetConnectAddress(Candidate)` | **Required.** Address for ClientTravel to reach a candidate once it hosts. |
| `GetLocalHostAddress()` | Address others use to reach this machine while it hosts. |
| `GetMemberPresence(PlayerId)` | Present / Gone / Unknown. Enables rejoin and skipping candidates who left. |
| `IsCandidateAvailable(Candidate)` | Election: false skips the candidate. Default: not known to be gone. |
| `PublishHostReady(Epoch, NumPlayers)` | Announce that this machine hosts. Called when hosting starts and when the player count changes. |
| `ClearHostReady()` | This machine stopped hosting. |
| `PublishHostLoading(Epoch)` | This machine is loading the map as the successor for this epoch. |
| `IsCandidateLoading(Candidate, Epoch)` | True if that candidate published it is loading. Clients then wait up to **Max Candidate Load Time**. |
| `PublishHeartbeat(Beat)` | Called every `HeartbeatInterval` (5 s) while hosting. Write the number to the backend. |
| `GetHeartbeat(PlayerId, OutBeat)` | Read the number that player wrote. Return false if there is none. A host whose beat has not changed for `HeartbeatTimeout` (15 s) counts as gone. |
| `GetAnnouncedHosts(OutHosts)` | Every announcement visible in the backend. Return false if there is no such channel. |
| `IsAnnouncementTrusted(Host)` | Return false when the announced address does not belong to the member who wrote it. Such announcements are ignored. Default: true. See [Who can announce a host](../features/lost-connection#who-can-announce-a-host). |
| `IsSameMember(KeyA, KeyB)` | True when two host keys or player ids mean the same member. Default: string comparison. |
| `GetTrustedHosts(OutHosts)` | Not virtual. `GetAnnouncedHosts` without the announcements that are not trusted. Use it when you pick a host yourself. |
| `NeedsCandidateIpAddress()` | Return false when `GetConnectAddress` does not use `Candidate.IpAddress`. The players' IP addresses are then not sent to the other clients. Default: true. |
| `FindAnnouncedHost(...)` | For players not connected yet. Default: highest epoch, then most players. Fills in the host's id, address and epoch. |
| `CanSeeLobby()` | False when this machine cannot read the backend. Clients then connect to the candidate directly. Default: true. |
| `GetDirectConnectAddresses(Candidate, OutAddresses)` | Addresses tried when `CanSeeLobby()` is false. Default: `GetConnectAddress`. |
| `ScoreCandidate(PlayerState)` | Host side, lower is better. Default: ping. |
| `BeginWaitingForHost` / `StopWaitingForHost` | Client side, while waiting for a candidate. |
| `IsOnline()` | False fires **On Host Connection Lost** on the host. Default: true. |
| `GetDebugInfo(OutLines)` | Extra text for the **Adapter** line of the [debug overlay](../getting_started/testing#debug-overlay). |
| `Initialize` / `Deinitialize` | Lifetime, tied to the subsystem. |

If your backend pushes events, call `UHostMigrationSubsystem::HandleHostAnnounced` when an announcement arrives. When
your backend becomes usable after hosting started, call `RefreshHostAnnouncement`. If the player can move to another
lobby, call `NotifyLobbyChanged` when that happens: it counts as leaving the match, and a host with players hands the old
match over first. `IsInNetworkedMatch` tells whether this machine is a client or a listen host.

## Example

An adapter for your own matchmaking service. `FMyBackend` stands for your code.

```cpp
// MyBackendAdapter.h
#pragma once

#include "CoreMinimal.h"
#include "HostMigrationSessionAdapter.h"
#include "MyBackendAdapter.generated.h"

UCLASS()
class UMyBackendAdapter : public UHostMigrationSessionAdapter
{
	GENERATED_BODY()

public:
	virtual FString GetConnectAddress(const FHostMigrationCandidate& Candidate) const override;
	virtual FString GetLocalHostAddress() const override;
	virtual bool NeedsCandidateIpAddress() const override { return false; }
	virtual void PublishHostReady(int32 Epoch, int32 NumPlayers) override;
	virtual void ClearHostReady() override;
	virtual bool GetAnnouncedHosts(TArray<FHostMigrationAnnouncement>& OutHosts) const override;
};
```

```cpp
// MyBackendAdapter.cpp
#include "MyBackendAdapter.h"
#include "MyBackend.h"

FString UMyBackendAdapter::GetConnectAddress(const FHostMigrationCandidate& Candidate) const
{
	return FMyBackend::GetAddress(Candidate.NetId.ToString());
}

FString UMyBackendAdapter::GetLocalHostAddress() const
{
	return FMyBackend::GetMyAddress();
}

void UMyBackendAdapter::PublishHostReady(int32 Epoch, int32 NumPlayers)
{
	FMyBackend::SetMyHost(GetLocalHostAddress(), Epoch, NumPlayers);
}

void UMyBackendAdapter::ClearHostReady()
{
	FMyBackend::ClearMyHost();
}

bool UMyBackendAdapter::GetAnnouncedHosts(TArray<FHostMigrationAnnouncement>& OutHosts) const
{
	for (const FMyBackendHost& Host : FMyBackend::GetHosts())
	{
		FHostMigrationAnnouncement& Announcement = OutHosts.AddDefaulted_GetRef();
		Announcement.HostKey = Host.PlayerId;   // the same string as NetId.ToString()
		Announcement.Address = Host.Address;
		Announcement.Epoch = Host.Epoch;
		Announcement.NumPlayers = Host.NumPlayers;
	}
	return true;
}
```

A direct subclass of `UHostMigrationSessionAdapter` needs announcements, as above or through `HandleHostAnnounced`.
Without them clients time out on every candidate. If you only know addresses, subclass `UHostMigrationAdapter_Null`
instead: it assumes the successor is up after **Assumed Host Delay**.

The Null adapter exposes **Listen Port**, **Assumed Host Delay**, and **Take Over Session** as class defaults.
See [LAN fallback settings](../blueprint/blueprint-adapter#lan-fallback-settings) for defaults and when each applies.

## Why not one adapter on top of the Online Subsystem?

Host migration needs per-member data that every member can write.

- **OSSv1** (`IOnlineSubsystem`): only the session owner writes session data, and member settings are not
  implemented by every backend. EOS has them, Steam does not.
- **OSSv2** (`UE::Online::ILobbies`): has member attributes and member-left events, but in 5.8 only EOS and Null
  implement Lobbies.

So Steam and EOS each have their own adapter, working on Steam lobbies and EOS lobbies directly.
