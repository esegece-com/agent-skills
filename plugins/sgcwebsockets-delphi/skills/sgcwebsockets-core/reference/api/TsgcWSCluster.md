# TsgcWSCluster

unit: sgcWebSocket_Cluster
Edition: Enterprise

Add `sgcWebSocket_Cluster` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcWSCluster enables multi-node clustering so a publish or Presence event on one server node reaches subscribers connected to another node, through a pluggable backplane.

TsgcWSCluster enables multi-node clustering for sgcWebSockets servers. A single server process can only deliver a published message to the clients connected to that same process. When you scale out behind a load balancer, a client subscribed to a channel on node A never receives a message published on node B. TsgcWSCluster solves this by forwarding publishes and Presence events between nodes over a backplane, so the existing Publish / channel / Presence APIs keep working unchanged across the whole cluster.

Clustering is a **server feature** and requires the **Enterprise** edition. The backplane is pluggable through the **EngineType** property: **clusterMesh** (the default) needs zero external infrastructure, while **clusterRedis** reuses an existing Redis server as the transport. Once a protocol server is attached, every message published on any node is replicated to the other nodes automatically without any manual event wiring.

**Quick Start**

**1.** Drop a **TsgcWSCluster** component on the form, together with a server and a **TsgcWSPServer_sgc** protocol component.

**2.** Choose the engine, the listener port and the peers (mesh engine):

**3.** Attach the protocol server so its publishes are clustered, then start the cluster and the server:

```pascal
    sgcWSCluster1.EngineType := clusterMesh;
    sgcWSCluster1.ClusterPort := 5410;
    sgcWSCluster1.Peers.Add('192.168.1.101:5410');
    sgcWSCluster1.Peers.Add('192.168.1.102:5410');
    sgcWSCluster1.Attach(sgcWSPServer_sgc1);
    sgcWSCluster1.Start;
    sgcWebSocketServer1.Active := True;
```

```cpp
    sgcWSCluster1->EngineType = clusterMesh;
    sgcWSCluster1->ClusterPort = 5410;
    sgcWSCluster1->Peers->Add("192.168.1.101:5410");
    sgcWSCluster1->Peers->Add("192.168.1.102:5410");
    sgcWSCluster1->Attach(sgcWSPServer_sgc1);
    sgcWSCluster1->Start();
    sgcWebSocketServer1->Active = true;
```

**Engine Types**

**What it does:** EngineType selects the backplane used to move messages between nodes. **clusterMesh** needs no external service: every node opens a listener on its own *ClusterPort* and dials the addresses listed in *Peers*, forming a direct full mesh. **clusterRedis** publishes and subscribes on a shared Redis channel, so nodes never connect to each other directly — Redis is the single hub.

**When to use it:** Pick **clusterMesh** for a small, fixed set of nodes where you do not want to run any extra infrastructure. Pick **clusterRedis** when you already operate a Redis server, when the node set changes frequently, or when you want a central point that every node trusts.

| **Value** | **Infrastructure** | **Description** |
| --- | --- | --- |
| clusterMesh | None | Each node listens on ClusterPort and connects to the addresses in Peers. Default engine. Available in Delphi, C++Builder and .NET. |
| clusterRedis | Redis server | Nodes exchange messages through a shared Redis Pub/Sub channel. Delphi and C++Builder only in this release. |

**Note (.NET):** the .NET implementation supports the Mesh engine only. Setting EngineType to clusterRedis raises a NotSupported error.

**Attaching Protocols**

**What it does:** Attach connects a server-side pub/sub protocol to the cluster so its publishes and Presence events are replicated to the other nodes. Attach the sgc protocol server (**TsgcWSPServer_sgc**) to cluster channel messages, and optionally the Presence server (**TsgcWSPServer_Presence**) to make Presence cluster-wide. In .NET assign the *Protocol* and/or *Server* properties instead of calling Attach.

```pascal
    sgcWSCluster1.Attach(sgcWSPServer_sgc1);       // cluster channel publishes
    sgcWSCluster1.Attach(sgcWSPServer_Presence1);  // cluster-wide Presence
```

```cpp
    sgcWSCluster1->Attach(sgcWSPServer_sgc1);       // cluster channel publishes
    sgcWSCluster1->Attach(sgcWSPServer_Presence1);  // cluster-wide Presence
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

```pascal
    // Node A (192.168.1.101) - mesh engine
    sgcWSCluster1.EngineType := clusterMesh;
    sgcWSCluster1.NodeId := 'node-a';
    sgcWSCluster1.ClusterPort := 5410;
    sgcWSCluster1.Peers.Add('192.168.1.102:5410');

    // Cluster channel publishes and cluster-wide Presence
    sgcWSCluster1.Attach(sgcWSPServer_sgc1);
    sgcWSCluster1.Attach(sgcWSPServer_Presence1);

    // React to peer links coming up and down
    sgcWSCluster1.OnPeerConnected := ClusterPeerConnected;
    sgcWSCluster1.OnPeerDisconnected := ClusterPeerDisconnected;

    // Start the cluster, then the server
    sgcWSCluster1.Start;
    sgcWebSocketServer1.Active := True;

    // A publish on this node now reaches subscribers on node-b too
    sgcWSPServer_sgc1.WriteData('A message for every node', 'news');

    procedure TForm1.ClusterPeerConnected(Sender: TObject; const aPeer: string);
    begin
      Log('Peer connected: ' + aPeer);
    end;

    procedure TForm1.ClusterPeerDisconnected(Sender: TObject; const aPeer: string);
    begin
      Log('Peer disconnected: ' + aPeer);
    end;
```

```cpp
    // Node A (192.168.1.101) - mesh engine
    sgcWSCluster1->EngineType = clusterMesh;
    sgcWSCluster1->NodeId = "node-a";
    sgcWSCluster1->ClusterPort = 5410;
    sgcWSCluster1->Peers->Add("192.168.1.102:5410");

    // Cluster channel publishes and cluster-wide Presence
    sgcWSCluster1->Attach(sgcWSPServer_sgc1);
    sgcWSCluster1->Attach(sgcWSPServer_Presence1);

    // React to peer links coming up and down
    sgcWSCluster1->OnPeerConnected = ClusterPeerConnected;
    sgcWSCluster1->OnPeerDisconnected = ClusterPeerDisconnected;

    // Start the cluster, then the server
    sgcWSCluster1->Start();
    sgcWebSocketServer1->Active = true;

    // A publish on this node now reaches subscribers on node-b too
    sgcWSPServer_sgc1->WriteData("A message for every node", "news");

    void __fastcall TForm1::ClusterPeerConnected(TObject *Sender, const String aPeer)
    {
      Log("Peer connected: " + aPeer);
    }

    void __fastcall TForm1::ClusterPeerDisconnected(TObject *Sender, const String aPeer)
    {
      Log("Peer disconnected: " + aPeer);
    }
```

**Requirements**

TsgcWSCluster is a server component available in the **Enterprise** edition. It works with the existing Publish, channel and Presence APIs unchanged: the only change needed to make an existing single-node server cluster-aware is to drop the component, attach the protocol server and start it. The mesh engine adds no external dependencies; the Redis engine requires a reachable Redis server.

**Thread Safety**

The cluster backplane runs on its own connections and synchronizes access to the peer list and routing tables with internal critical sections. The public methods can be called from server event handlers, timer threads or background workers without external synchronization.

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

## Method details

### Start

Starts the cluster backplane.

```pascal
procedure Start;
```

```cpp
void __fastcall Start();
```

**Remarks**

Starts the backplane and marks the component `Active`. With the mesh engine it opens the listener on `ClusterPort` and dials the addresses in `Peers`; with the Redis engine it connects to the Redis server and subscribes to `RedisChannel`. If `NodeId` is empty a GUID is generated at this point. Configure `EngineType`, the engine settings and the attached protocols before calling Start. Starting the cluster is independent of starting the server; a common order is to Start the cluster first and then set the server Active.

**Example**

```pascal
sgcWSCluster1.Attach(sgcWSPServer_sgc1);
sgcWSCluster1.Start;
sgcWebSocketServer1.Active := True;
```

### Stop

Stops the cluster backplane and drops every peer link.

```pascal
procedure Stop;
```

```cpp
void __fastcall Stop();
```

**Remarks**

Stops the backplane: it closes the mesh listener and all peer links, or unsubscribes from the Redis channel, and sets `Active` to False. After Stop the node no longer replicates publishes or Presence events to the cluster, and messages from other nodes are no longer received. The attached protocols remain attached, so the node can rejoin the cluster by calling `Start` again without re-attaching them. Stop is called automatically when the component is destroyed.

**Example**

```pascal
// Take this node out of the cluster
sgcWSCluster1.Stop;
```

### Attach

Attaches a server-side pub/sub protocol so its publishes are clustered.

```pascal
procedure Attach(const aRoutable: IsgcWSClusterRoutable);
```

```cpp
void __fastcall Attach(const _di_IsgcWSClusterRoutable aRoutable);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aRoutable` | `IsgcWSClusterRoutable` | The server-side pub/sub protocol to cluster: the sgc protocol server (`TsgcWSPServer_sgc`) for channel publishes, and optionally the Presence server (`TsgcWSPServer_Presence`) for cluster-wide Presence. |

**Remarks**

Connects a protocol to the cluster so that every message it publishes is replicated to the other nodes, and messages received from other nodes are delivered to its local subscribers. Attach the `TsgcWSPServer_sgc` protocol server to cluster channel publishes; additionally attach the `TsgcWSPServer_Presence` server to make Presence cluster-wide. You can attach more than one routable. After attaching, the existing Publish, channel and Presence APIs keep working unchanged but now span the whole cluster. In .NET there is no Attach method: assign the `Protocol` property (the sgc protocol server) and the `Server` property instead.

**Example**

```pascal
// Cluster channel publishes and Presence
sgcWSCluster1.Attach(sgcWSPServer_sgc1);
sgcWSCluster1.Attach(sgcWSPServer_Presence1);
sgcWSCluster1.Start;
```

### Detach

Detaches a protocol previously attached with Attach.

```pascal
procedure Detach(const aRoutable: IsgcWSClusterRoutable);
```

```cpp
void __fastcall Detach(const _di_IsgcWSClusterRoutable aRoutable);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aRoutable` | `IsgcWSClusterRoutable` | The protocol previously passed to Attach (for example the sgc protocol server or the Presence server) that should stop being clustered. |

**Remarks**

Disconnects a routable from the cluster so its publishes are no longer replicated to the other nodes and incoming cluster messages are no longer delivered to its local subscribers. The protocol keeps serving its locally connected clients; only the cross-node replication for that protocol stops. Use it to stop clustering a specific protocol while leaving others attached. In .NET there is no Detach method: clear the `Protocol` and `Server` properties instead.

**Example**

```pascal
// Stop clustering the Presence server, keep channel publishes clustered
sgcWSCluster1.Detach(sgcWSPServer_Presence1);
```

