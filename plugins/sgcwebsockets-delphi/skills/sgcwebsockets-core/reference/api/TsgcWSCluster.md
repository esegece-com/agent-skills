# TsgcWSCluster

unit: sgcWebSocket_Cluster
Edition: Enterprise

Add `sgcWebSocket_Cluster` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean (read-only)` | `Boolean` | `__property bool Active /* read-only */;` | Read-only flag that is True while the backplane is started. |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` | Master switch that turns the whole cluster on or off. |
| `EngineType: TsgcWSClusterEngineType` | [TsgcWSClusterEngineType](../types/TsgcWSClusterEngineType.md) | `__property TsgcWSClusterEngineType EngineType;` | Backplane engine: mesh (zero infrastructure) or Redis (Delphi only). |
| `NodeId: string` | `string` | `__property UnicodeString NodeId;` | Unique node identifier, auto-generated as a GUID on Start when empty. |
| `ClusterPort: Integer` | `Integer` | `__property int ClusterPort;` | Mesh listener port for this node. |
| `Peers: TStringList` | `TStringList` | `__property TStringList * Peers;` | Peer nodes as "host:port" lines. |
| `RedisHost: string` | `string` | `__property UnicodeString RedisHost;` | Redis server host (Delphi only). |
| `RedisPort: Integer` | `Integer` | `__property int RedisPort;` | Redis server port (Delphi only). |
| `RedisPassword: string` | `string` | `__property UnicodeString RedisPassword;` | Optional Redis AUTH password (Delphi only). |
| `RedisChannel: string` | `string` | `__property UnicodeString RedisChannel;` | Shared Redis Pub/Sub channel name (Delphi only). |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect: TsgcWSClusterNotifyEvent` | [TsgcWSClusterNotifyEvent](../types/TsgcWSClusterNotifyEvent.md) | `__property TsgcWSClusterNotifyEvent OnConnect;` | Fired when the cluster backplane has started. |
| `OnDisconnect: TsgcWSClusterNotifyEvent` | [TsgcWSClusterNotifyEvent](../types/TsgcWSClusterNotifyEvent.md) | `__property TsgcWSClusterNotifyEvent OnDisconnect;` | Fired when the cluster backplane has stopped. |
| `OnClusterMessage: TsgcWSClusterOnClusterMessage` | [TsgcWSClusterOnClusterMessage](../types/TsgcWSClusterOnClusterMessage.md) | `__property TsgcWSClusterOnClusterMessage OnClusterMessage;` | Fired when a message arrives from another node. |
| `OnPeerConnected: TsgcWSClusterPeerEvent` | [TsgcWSClusterPeerEvent](../types/TsgcWSClusterPeerEvent.md) | `__property TsgcWSClusterPeerEvent OnPeerConnected;` | Fired when a peer link comes up. |
| `OnPeerDisconnected: TsgcWSClusterPeerEvent` | [TsgcWSClusterPeerEvent](../types/TsgcWSClusterPeerEvent.md) | `__property TsgcWSClusterPeerEvent OnPeerDisconnected;` | Fired when a peer link goes down. |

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
void __fastcall RegisterRoutable(const _di_IsgcWSClusterRoutable aHandler);
void __fastcall UnregisterRoutable(const _di_IsgcWSClusterRoutable aHandler);
void __fastcall Forward(TsgcWSClusterMessage * const aMsg);
void __fastcall Attach(const _di_IsgcWSClusterRoutable aRoutable);
void __fastcall Detach(const _di_IsgcWSClusterRoutable aRoutable);
int __fastcall ConnectedPeerCount();
bool __fastcall Ready();
```

| Methods | Description |
| --- | --- |
| `Start` | Starts the cluster backplane. |
| `Stop` | Stops the cluster backplane and drops every peer link. |
| `Attach` | Attaches a server-side pub/sub protocol so its publishes are clustered. |
| `Detach` | Detaches a protocol previously attached with Attach. |
| `ConnectedPeerCount` | Read-only count of currently connected peer links. |
| `Ready` | Read-only flag that is True when the configured peers are connected. |

