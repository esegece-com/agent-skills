# TsgcTURNClient_Allocation

kind: class
unit: sgcP2P_TURN_Client

## Properties

| Delphi | Type |
| --- | --- |
| `LocalIP: String` | `String` |
| `LocalPort: Word` | `Word` |
| `PeerIP: string` | `string` |
| `PeerPort: Word` | `Word` |
| `Family: TwsIPVersion` | [TwsIPVersion](./TwsIPVersion.md) |
| `Lifetime: Cardinal` | `Cardinal` |
| `RelayedFamily: TwsIPVersion` | [TwsIPVersion](./TwsIPVersion.md) |
| `RelayedIP: string` | `string` |
| `RelayedPort: Word` | `Word` |
| `LastUpdate: TDateTime` | `TDateTime` |
| `NextRefresh: TDateTime (read-only)` | `TDateTime` |
| `Username: string` | `string` |
| `Password: string` | `string` |
| `Permissions: TsgcTURNAllocationPermissions` | [TsgcTURNAllocationPermissions](./TsgcTURNAllocationPermissions.md) |
| `Channels: TsgcTURNChannels` | [TsgcTURNChannels](./TsgcTURNChannels.md) |

## Methods

```pascal
procedure Reset;
```

