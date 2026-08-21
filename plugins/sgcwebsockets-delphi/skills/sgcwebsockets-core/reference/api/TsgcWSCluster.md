# TsgcWSCluster

unit: sgcWebSocket_Cluster
Edition: Enterprise

Add `sgcWebSocket_Cluster` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Active: Boolean (read-only)` | `Boolean` | `__property bool Active /* read-only */;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `EngineType: TsgcWSClusterEngineType` | [TsgcWSClusterEngineType](../types/TsgcWSClusterEngineType.md) | `__property TsgcWSClusterEngineType * EngineType;` |
| `NodeId: string` | `string` | `__property UnicodeString NodeId;` |
| `ClusterPort: Integer` | `Integer` | `__property int ClusterPort;` |
| `Peers: TStringList` | `TStringList` | `__property TStringList * Peers;` |
| `RedisHost: string` | `string` | `__property UnicodeString RedisHost;` |
| `RedisPort: Integer` | `Integer` | `__property int RedisPort;` |
| `RedisPassword: string` | `string` | `__property UnicodeString RedisPassword;` |
| `RedisChannel: string` | `string` | `__property UnicodeString RedisChannel;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnConnect: TsgcWSClusterNotifyEvent` | [TsgcWSClusterNotifyEvent](../types/TsgcWSClusterNotifyEvent.md) | `__property TsgcWSClusterNotifyEvent OnConnect;` |
| `OnDisconnect: TsgcWSClusterNotifyEvent` | [TsgcWSClusterNotifyEvent](../types/TsgcWSClusterNotifyEvent.md) | `__property TsgcWSClusterNotifyEvent OnDisconnect;` |
| `OnClusterMessage: TsgcWSClusterOnClusterMessage` | [TsgcWSClusterOnClusterMessage](../types/TsgcWSClusterOnClusterMessage.md) | `__property TsgcWSClusterOnClusterMessage * OnClusterMessage;` |
| `OnPeerConnected: TsgcWSClusterPeerEvent` | [TsgcWSClusterPeerEvent](../types/TsgcWSClusterPeerEvent.md) | `__property TsgcWSClusterPeerEvent OnPeerConnected;` |
| `OnPeerDisconnected: TsgcWSClusterPeerEvent` | [TsgcWSClusterPeerEvent](../types/TsgcWSClusterPeerEvent.md) | `__property TsgcWSClusterPeerEvent OnPeerDisconnected;` |

## Methods

Delphi

```pascal
procedure Start;
procedure Stop;
procedure RegisterRoutable(const aHandler: IsgcWSClusterRoutable);
procedure UnregisterRoutable(const aHandler: IsgcWSClusterRoutable);
procedure Forward(const aMsg: TsgcWSClusterMessage);
procedure Attach(const aRoutable: IsgcWSClusterRoutable);
procedure Detach(const aRoutable: IsgcWSClusterRoutable);
function ConnectedPeerCount: Integer;
function Ready: Boolean;
```

C++Builder

```cpp
void __fastcall Start();
void __fastcall Stop();
void __fastcall RegisterRoutable(const IsgcWSClusterRoutable aHandler);
void __fastcall UnregisterRoutable(const IsgcWSClusterRoutable aHandler);
void __fastcall Forward(const TsgcWSClusterMessage * aMsg);
void __fastcall Attach(const IsgcWSClusterRoutable aRoutable);
void __fastcall Detach(const IsgcWSClusterRoutable aRoutable);
int __fastcall ConnectedPeerCount();
bool __fastcall Ready();
```

