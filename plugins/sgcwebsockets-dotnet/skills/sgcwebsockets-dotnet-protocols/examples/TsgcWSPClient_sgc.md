# TsgcWSPClient_sgc - Example

From the shipped demo `02.WebSocket_Protocols\14.MultiNode_Clustering\ClusterMultiNode\FRMClusterMultiNode.cs`, trimmed to the parts that touch
`TsgcWSPClient_sgc`. Open the demo for the whole program.

```csharp
using System;
using System.Drawing;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcWSPClient_sgc FCliProtoA;
        private TsgcWSPClient_sgc FCliProtoB;
        private void BuildNodes()
        {
            // ============================================================
            // ... NODE A : WebSocket server :5001 + sgc protocol + cluster :5410
            // ============================================================
            FServerA = new TsgcWebSocketServer();
            FServerA.Port = CS_WS_PORT_A;
            FServerA.NotifyEvents = TwsNotifyEvent.neAsynchronous;

            FSrvProtoA = new TsgcWSPServer_sgc();
            FSrvProtoA.Server = FServerA;

            FClusterA = new TsgcWSCluster();
            FClusterA.Enabled = true;
            FClusterA.EngineType = TsgcWSClusterEngineType.clusterMesh;
            FClusterA.NodeId = "NODE-A";
            FClusterA.ClusterPort = CS_CLUSTER_PORT_A;
            FClusterA.Peers.Clear();
            FClusterA.Peers.Add("127.0.0.1:" + CS_CLUSTER_PORT_B.ToString());
            // ... the managed TsgcWSCluster.Attach() only registers the protocol as a
            // ... cluster routable; Start() additionally needs to resolve WHICH sgc
            // ... protocol/state to run the mesh over, which it does through this
            // ... Protocol property (Attach() alone leaves it null and Start() throws).
            FClusterA.Protocol = FSrvProtoA;
            FClusterA.OnConnect += DoClusterAConnect;
            // ... OnPeerConnected = a real outbound peer link came up (backplane ready)
            FClusterA.OnPeerConnected += DoClusterAPeerConnected;

            // ============================================================
            // ... NODE B : WebSocket server :5002 + sgc protocol + cluster :5411
            // ============================================================
            FServerB = new TsgcWebSocketServer();
            FServerB.Port = CS_WS_PORT_B;
            FServerB.NotifyEvents = TwsNotifyEvent.neAsynchronous;

            FSrvProtoB = new TsgcWSPServer_sgc();
            FSrvProtoB.Server = FServerB;

            FClusterB = new TsgcWSCluster();
            FClusterB.Enabled = true;
            FClusterB.EngineType = TsgcWSClusterEngineType.clusterMesh;
            FClusterB.NodeId = "NODE-B";
            FClusterB.ClusterPort = CS_CLUSTER_PORT_B;
            FClusterB.Peers.Clear();
            FClusterB.Peers.Add("127.0.0.1:" + CS_CLUSTER_PORT_A.ToString());
            FClusterB.Protocol = FSrvProtoB;
            FClusterB.OnConnect += DoClusterBConnect;
            // ... OnPeerConnected = a real outbound peer link came up (backplane ready)
            FClusterB.OnPeerConnected += DoClusterBPeerConnected;

            // ============================================================
            // ... Client A -> Node A  /  Client B -> Node B
            // ============================================================
            FClientA = new TsgcWebSocketClient();
            FClientA.Host = "127.0.0.1";
            FClientA.Port = CS_WS_PORT_A;
            FClientA.NotifyEvents = TwsNotifyEvent.neAsynchronous;

            FCliProtoA = new TsgcWSPClient_sgc();
            FCliProtoA.Client = FClientA;
            FCliProtoA.OnConnect += DoClientAConnect;
            FCliProtoA.OnDisconnect += DoClientADisconnect;
            FCliProtoA.OnSubscription += DoClientASubscription;
            FCliProtoA.OnEvent += DoClientAEvent;
            FCliProtoA.OnMessage += (connection, text) => DoClientAEvent(connection, CS_CHANNEL, text);
            FCliProtoA.OnError += DoClientError;

            FClientB = new TsgcWebSocketClient();
            FClientB.Host = "127.0.0.1";
            FClientB.Port = CS_WS_PORT_B;
            FClientB.NotifyEvents = TwsNotifyEvent.neAsynchronous;

            FCliProtoB = new TsgcWSPClient_sgc();
            FCliProtoB.Client = FClientB;
            FCliProtoB.OnConnect += DoClientBConnect;
            FCliProtoB.OnDisconnect += DoClientBDisconnect;
            FCliProtoB.OnSubscription += DoClientBSubscription;
            FCliProtoB.OnEvent += DoClientBEvent;
            FCliProtoB.OnMessage += (connection, text) => DoClientBEvent(connection, CS_CHANNEL, text);
            FCliProtoB.OnError += DoClientError;
        }
```
