# TsgcWSCluster

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Cluster

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcWSCluster enables multi-node clustering so a publish or Presence event on one server node reaches subscribers connected to another node, through a pluggable backplane.

TsgcWSCluster enables multi-node clustering for sgcWebSockets servers. A single server process can only deliver a published message to the clients connected to that same process. When you scale out behind a load balancer, a client subscribed to a channel on node A never receives a message published on node B. TsgcWSCluster solves this by forwarding publishes and Presence events between nodes over a backplane, so the existing Publish / channel / Presence APIs keep working unchanged across the whole cluster.

Clustering is a **server feature** and requires the **Enterprise** edition. The backplane is pluggable through the **EngineType** property: **clusterMesh** (the default) needs zero external infrastructure, while **clusterRedis** reuses an existing Redis server as the transport. Once a protocol server is attached, every message published on any node is replicated to the other nodes automatically without any manual event wiring.

**Quick Start**

**1.** Drop a **TsgcWSCluster** component on the form, together with a server and a **TsgcWSPServer_sgc** protocol component.

**2.** Choose the engine, the listener port and the peers (mesh engine):

**3.** Attach the protocol server so its publishes are clustered, then start the cluster and the server:

```csharp
    var cluster = new TsgcWSCluster();
    cluster.EngineType = ClusterEngineType.Mesh;
    cluster.ClusterPort = 5414;
    cluster.Peers.Add("192.168.1.101:5414");
    cluster.Protocol = sgcProtocol;   // TsgcWSProtocol_sgc_Server
    cluster.Start();
```

**Engine Types**

**What it does:** EngineType selects the backplane used to move messages between nodes. **clusterMesh** needs no external service: every node opens a listener on its own ClusterPort and dials the addresses listed in Peers, forming a direct full mesh. **clusterRedis** publishes and subscribes on a shared Redis channel, so nodes never connect to each other directly — Redis is the single hub.

**When to use it:** Pick **clusterMesh** for a small, fixed set of nodes where you do not want to run any extra infrastructure. Pick **clusterRedis** when you already operate a Redis server, when the node set changes frequently, or when you want a central point that every node trusts.

| **Value** | **Infrastructure** | **Description** |
| --- | --- | --- |
| clusterMesh | None | Each node listens on ClusterPort and connects to the addresses in Peers. Default engine. Available in Delphi, C++Builder and .NET. |
| clusterRedis | Redis server | Nodes exchange messages through a shared Redis Pub/Sub channel. Delphi and C++Builder only in this release. |

**Note (.NET):** the .NET implementation supports the Mesh engine only. Setting EngineType to clusterRedis raises a NotSupported error.

**Attaching Protocols**

**What it does:** Attach connects a server-side pub/sub protocol to the cluster so its publishes and Presence events are replicated to the other nodes. Attach the sgc protocol server (**TsgcWSPServer_sgc**) to cluster channel messages, and optionally the Presence server (**TsgcWSPServer_Presence**) to make Presence cluster-wide. In .NET assign the Protocol and/or Server properties instead of calling Attach.

```csharp
    cluster.Protocol = sgcProtocol;   // TsgcWSProtocol_sgc_Server
    cluster.Server = server;          // makes Presence cluster-wide
```

**Properties**

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | False | Master switch. When False the cluster does not start and no messages are replicated. |
| EngineType | TsgcWSClusterEngineType | clusterMesh | Backplane engine: clusterMesh (zero infrastructure) or clusterRedis (Redis Pub/Sub, Delphi only). |
| NodeId | string | ‘’ | Unique node identifier. A GUID is generated automatically on Start when left empty. |
| ClusterPort | Integer | 5410 (Delphi) / 5414 (.NET) | Mesh listener port for this node. Each node connects to the peers on their own ClusterPort. |
| Peers | TStringList | empty | Peer nodes as "host:port" lines, one per line. Used by the mesh engine. |
| RedisHost | string | ‘127.0.0.1’ | Redis server host. Used when EngineType is clusterRedis. Delphi only. |
| RedisPort | Integer | 6379 | Redis server port. Used when EngineType is clusterRedis. Delphi only. |
| RedisPassword | string | ‘’ | Optional Redis AUTH password. Used when EngineType is clusterRedis. Delphi only. |
| RedisChannel | string | ‘sgccluster’ | Redis Pub/Sub channel shared by every node in the cluster. Delphi only. |
| ConnectedPeerCount | Integer | — | Read-only. Number of peer links currently connected. |
| Active | Boolean | — | Read-only. True while the cluster backplane is started. |
| Ready | Boolean | — | Read-only. True when the configured peers are connected, or when no peers are configured. |

**Events**

**OnConnect:** Fired when the cluster backplane has started.

**OnDisconnect:** Fired when the cluster backplane has stopped.

**OnPeerConnected:** Fired when a peer link comes up. Provides the peer address as "host:port".

**OnPeerDisconnected:** Fired when a peer link goes down. Provides the peer address as "host:port".

**OnClusterMessage:** Fired when a message arrives from another node. Provides the TsgcWSClusterMessage that was received.

**Note (.NET):** OnPeerConnected and OnPeerDisconnected are exposed as `Action<string>`, and an additional **OnClusterError** event reports backplane errors.

**Public Methods**

| **Method** | **Description** |
| --- | --- |
| Start | Starts the cluster backplane (opens the mesh listener and dials the peers, or subscribes to the Redis channel). |
| Stop | Stops the cluster backplane and drops every peer link. |
| Attach(aRoutable) | Attaches a server-side pub/sub protocol (the sgc protocol server, and optionally the Presence server) so its publishes and Presence events are clustered. |
| Detach(aRoutable) | Detaches a protocol previously attached with Attach, stopping replication of its messages. |

**Complete Example**

```csharp
    // Node A (192.168.1.101) - mesh engine only
    var cluster = new TsgcWSCluster();
    cluster.EngineType = ClusterEngineType.Mesh;
    cluster.NodeId = "node-a";
    cluster.ClusterPort = 5414;
    cluster.Peers.Add("192.168.1.102:5414");

    // Attach the protocol server and the server (cluster-wide Presence)
    cluster.Protocol = sgcProtocol;   // TsgcWSProtocol_sgc_Server
    cluster.Server = server;

    // React to peer links coming up and down
    cluster.OnPeerConnected += peer => Log("Peer connected: " + peer);
    cluster.OnPeerDisconnected += peer => Log("Peer disconnected: " + peer);
    cluster.OnClusterError += msg => Log("Cluster error: " + msg);

    // Start the cluster, then the server
    cluster.Start();
    server.Active = true;
```

**Requirements**

TsgcWSCluster is a server component available in the **Enterprise** edition. It works with the existing Publish, channel and Presence APIs unchanged: the only change needed to make an existing single-node server cluster-aware is to drop the component, attach the protocol server and start it. The mesh engine adds no external dependencies; the Redis engine requires a reachable Redis server.

**Thread Safety**

The cluster backplane runs on its own connections and synchronizes access to the peer list and routing tables with internal critical sections. The public methods can be called from server event handlers, timer threads or background workers without external synchronization.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; }` | `bool` | Read-only flag that is True while the backplane is started. |
| `int ClusterPort { get; set; }` | `int` | Mesh listener port for this node. |
| `int ConnectedPeerCount { get; }` | `int` | Read-only count of currently connected peer links. |
| `bool Enabled { get; set; }` | `bool` | Master switch that turns the whole cluster on or off. |
| `TsgcWSClusterEngineType EngineType { get; set; }` | [TsgcWSClusterEngineType](../types/TsgcWSClusterEngineType.md) | Backplane engine: mesh (zero infrastructure) or Redis (Delphi only). |
| `bool IsReady { get; }` | `bool` | |
| `string NodeId { get; set; }` | `string` | Unique node identifier, auto-generated as a GUID on Start when empty. |
| `IList<string> Peers { get; }` | `IList<string>` | Peer nodes as "host:port" lines. |
| `TsgcWSProtocol_Presence_Server PresenceProtocol { get; set; }` | [TsgcWSProtocol_Presence_Server](../types/TsgcWSProtocol_Presence_Server.md) | |
| `TsgcWSProtocol_sgc_Server Protocol { get; set; }` | [TsgcWSProtocol_sgc_Server](../types/TsgcWSProtocol_sgc_Server.md) | |
| `string RedisChannel { get; set; }` | `string` | Shared Redis Pub/Sub channel name (Delphi only). |
| `string RedisHost { get; set; }` | `string` | Redis server host (Delphi only). |
| `string RedisPassword { get; set; }` | `string` | Optional Redis AUTH password (Delphi only). |
| `int RedisPort { get; set; }` | `int` | Redis server port (Delphi only). |
| `TsgcWSServer Server { get; set; }` | [TsgcWSServer](../types/TsgcWSServer.md) | |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnClusterError` | `Action<Exception>` | |
| `OnClusterMessage` | `TsgcWSClusterOnClusterMessage` | Fired when a message arrives from another node. |
| `OnConnect` | `TsgcWSClusterNotifyEvent` | Fired when the cluster backplane has started. |
| `OnDisconnect` | `TsgcWSClusterNotifyEvent` | Fired when the cluster backplane has stopped. |
| `OnPeerConnected` | `TsgcWSClusterPeerEvent` | Fired when a peer link comes up. |
| `OnPeerDisconnected` | `TsgcWSClusterPeerEvent` | Fired when a peer link goes down. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Attach(IsgcWSClusterRoutable routable)` | `void` | Attaches a server-side pub/sub protocol so its publishes are clustered. |
| `void Detach(IsgcWSClusterRoutable routable)` | `void` | Detaches a protocol previously attached with Attach. |
| `void Dispose()` | `void` | |
| `void Forward(TsgcWSClusterMessage msg)` | `void` | |
| `bool Ready()` | `bool` | Read-only flag that is True when the configured peers are connected. |
| `void RegisterRoutable(IsgcWSClusterRoutable routable)` | `void` | |
| `void Start()` | `void` | Starts the cluster backplane. |
| `Task StartAsync(CancellationToken ct)` | `Task` | |
| `void Stop()` | `void` | Stops the cluster backplane and drops every peer link. |
| `Task StopAsync()` | `Task` | |
| `void UnregisterRoutable(IsgcWSClusterRoutable routable)` | `void` | |

## Method details

### Attach

Attaches a server-side pub/sub protocol so its publishes are clustered.

```csharp
void Attach(IsgcWSClusterRoutable routable);
```

**Remarks**

Connects a protocol to the cluster so that every message it publishes is replicated to the other nodes, and messages received from other nodes are delivered to its local subscribers. Attach the `TsgcWSPServer_sgc` protocol server to cluster channel publishes; additionally attach the `TsgcWSPServer_Presence` server to make Presence cluster-wide. You can attach more than one routable. After attaching, the existing Publish, channel and Presence APIs keep working unchanged but now span the whole cluster. In .NET there is no Attach method: assign the `Protocol` property (the sgc protocol server) and the `Server` property instead.

### Detach

Detaches a protocol previously attached with Attach.

```csharp
void Detach(IsgcWSClusterRoutable routable);
```

**Remarks**

Disconnects a routable from the cluster so its publishes are no longer replicated to the other nodes and incoming cluster messages are no longer delivered to its local subscribers. The protocol keeps serving its locally connected clients; only the cross-node replication for that protocol stops. Use it to stop clustering a specific protocol while leaving others attached. In .NET there is no Detach method: clear the `Protocol` and `Server` properties instead.

### Start

Starts the cluster backplane.

```csharp
void Start();
```

**Remarks**

Starts the backplane and marks the component `Active`. With the mesh engine it opens the listener on `ClusterPort` and dials the addresses in `Peers`; with the Redis engine it connects to the Redis server and subscribes to `RedisChannel`. If `NodeId` is empty a GUID is generated at this point. Configure `EngineType`, the engine settings and the attached protocols before calling Start. Starting the cluster is independent of starting the server; a common order is to Start the cluster first and then set the server Active.

### Stop

Stops the cluster backplane and drops every peer link.

```csharp
void Stop();
```

**Remarks**

Stops the backplane: it closes the mesh listener and all peer links, or unsubscribes from the Redis channel, and sets `Active` to False. After Stop the node no longer replicates publishes or Presence events to the cluster, and messages from other nodes are no longer received. The attached protocols remain attached, so the node can rejoin the cluster by calling `Start` again without re-attaching them. Stop is called automatically when the component is destroyed.

