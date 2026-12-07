# TsgcWSCluster

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Cluster

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; }` | `bool` |
| `int ClusterPort { get; set; }` | `int` |
| `int ConnectedPeerCount { get; }` | `int` |
| `bool Enabled { get; set; }` | `bool` |
| `TsgcWSClusterEngineType EngineType { get; set; }` | [TsgcWSClusterEngineType](../types/TsgcWSClusterEngineType.md) |
| `bool IsReady { get; }` | `bool` |
| `string NodeId { get; set; }` | `string` |
| `IList<string> Peers { get; }` | `IList<string>` |
| `TsgcWSProtocol_Presence_Server PresenceProtocol { get; set; }` | [TsgcWSProtocol_Presence_Server](../types/TsgcWSProtocol_Presence_Server.md) |
| `TsgcWSProtocol_sgc_Server Protocol { get; set; }` | [TsgcWSProtocol_sgc_Server](../types/TsgcWSProtocol_sgc_Server.md) |
| `string RedisChannel { get; set; }` | `string` |
| `string RedisHost { get; set; }` | `string` |
| `string RedisPassword { get; set; }` | `string` |
| `int RedisPort { get; set; }` | `int` |
| `TsgcWSServer Server { get; set; }` | [TsgcWSServer](../types/TsgcWSServer.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnClusterError` | `Action<Exception>` |
| `OnClusterMessage` | `TsgcWSClusterOnClusterMessage` |
| `OnConnect` | `TsgcWSClusterNotifyEvent` |
| `OnDisconnect` | `TsgcWSClusterNotifyEvent` |
| `OnPeerConnected` | `TsgcWSClusterPeerEvent` |
| `OnPeerDisconnected` | `TsgcWSClusterPeerEvent` |

## Methods

| Method | Returns |
| --- | --- |
| `void Attach(IsgcWSClusterRoutable routable)` | `void` |
| `void Detach(IsgcWSClusterRoutable routable)` | `void` |
| `void Dispose()` | `void` |
| `void Forward(TsgcWSClusterMessage msg)` | `void` |
| `bool Ready()` | `bool` |
| `void RegisterRoutable(IsgcWSClusterRoutable routable)` | `void` |
| `void Start()` | `void` |
| `Task StartAsync(CancellationToken ct)` | `Task` |
| `void Stop()` | `void` |
| `Task StopAsync()` | `Task` |
| `void UnregisterRoutable(IsgcWSClusterRoutable routable)` | `void` |

