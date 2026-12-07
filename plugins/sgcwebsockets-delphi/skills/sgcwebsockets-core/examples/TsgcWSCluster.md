# TsgcWSCluster - Example

Extracted from `uClusterMultiNode.pas` in the **02.WebSocket_Protocols/14.MultiNode_Clustering** demo: the interface `uses` clause, the `TsgcWSCluster` instance declarations and the routines that use them.

API reference: [TsgcWSCluster](../reference/api/TsgcWSCluster.md)
Source demo: `02.WebSocket_Protocols/14.MultiNode_Clustering` (file `uClusterMultiNode.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls,
  // sgc
  sgcWebSocket_Classes, sgcWebSocket_Classes_Indy, sgcWebSocket,
  sgcWebSocket_Server, sgcWebSocket_Client, sgcWebSocket_Protocols,
  sgcWebSocket_Protocol_sgc_Server, sgcWebSocket_Protocol_sgc_Client,
  sgcWebSocket_Cluster, sgcWebSocket_Cluster_Classes, sgcWebSocket_Types,
  sgcBase_Classes;

    FClusterA: TsgcWSCluster;
    FClusterB: TsgcWSCluster;

procedure TfrmClusterMultiNode.BuildNodes;
begin
  // ============================================================
  // ... NODE A : WebSocket server :5001 + sgc protocol + cluster :5410
  // ============================================================
  FServerA := TsgcWebSocketServer.Create(Self);
  FServerA.Port := CS_WS_PORT_A;
  FServerA.NotifyEvents := neAsynchronous;

  FSrvProtoA := TsgcWSPServer_sgc.Create(Self);
  FSrvProtoA.Server := FServerA;

  FClusterA := TsgcWSCluster.Create(Self);
  FClusterA.Enabled := True;
  FClusterA.EngineType := clusterMesh;
  FClusterA.NodeId := 'NODE-A';
  FClusterA.ClusterPort := CS_CLUSTER_PORT_A;
  FClusterA.Peers.Clear;
  FClusterA.Peers.Add('127.0.0.1:' + IntToStr(CS_CLUSTER_PORT_B));
  FClusterA.OnConnect := DoClusterAConnect;
  // ... OnPeerConnected = a real outbound peer link came up (backplane ready)
  FClusterA.OnPeerConnected := DoClusterAPeerConnected;

  // ============================================================
  // ... NODE B : WebSocket server :5002 + sgc protocol + cluster :5411
  // ============================================================
  FServerB := TsgcWebSocketServer.Create(Self);
  FServerB.Port := CS_WS_PORT_B;
  FServerB.NotifyEvents := neAsynchronous;

  FSrvProtoB := TsgcWSPServer_sgc.Create(Self);
  FSrvProtoB.Server := FServerB;

  FClusterB := TsgcWSCluster.Create(Self);
  FClusterB.Enabled := True;
  FClusterB.EngineType := clusterMesh;
  FClusterB.NodeId := 'NODE-B';
  FClusterB.ClusterPort := CS_CLUSTER_PORT_B;
  FClusterB.Peers.Clear;
  FClusterB.Peers.Add('127.0.0.1:' + IntToStr(CS_CLUSTER_PORT_A));
  FClusterB.OnConnect := DoClusterBConnect;
  // ... OnPeerConnected = a real outbound peer link came up (backplane ready)
  FClusterB.OnPeerConnected := DoClusterBPeerConnected;

  // ============================================================
  // ... Client A -> Node A  /  Client B -> Node B
  // ============================================================
  FClientA := TsgcWebSocketClient.Create(Self);
  FClientA.Host := '127.0.0.1';
  FClientA.Port := CS_WS_PORT_A;
  FClientA.NotifyEvents := neAsynchronous;

  FCliProtoA := TsgcWSPClient_sgc.Create(Self);
  FCliProtoA.Client := FClientA;
  FCliProtoA.OnConnect := DoClientAConnect;
  FCliProtoA.OnDisconnect := DoClientADisconnect;
  FCliProtoA.OnSubscription := DoClientASubscription;
  FCliProtoA.OnEvent := DoClientAEvent;
  FCliProtoA.OnError := DoClientError;

  FClientB := TsgcWebSocketClient.Create(Self);
  FClientB.Host := '127.0.0.1';
  FClientB.Port := CS_WS_PORT_B;
  FClientB.NotifyEvents := neAsynchronous;

  FCliProtoB := TsgcWSPClient_sgc.Create(Self);
  FCliProtoB.Client := FClientB;
  FCliProtoB.OnConnect := DoClientBConnect;
  FCliProtoB.OnDisconnect := DoClientBDisconnect;
  FCliProtoB.OnSubscription := DoClientBSubscription;
  FCliProtoB.OnEvent := DoClientBEvent;
  FCliProtoB.OnError := DoClientError;
end;

procedure TfrmClusterMultiNode.StopAll;
begin
  // ... stop clients first, then clusters, then servers
  if Assigned(FClientA) and FClientA.Active then
    FClientA.Active := False;
  if Assigned(FClientB) and FClientB.Active then
    FClientB.Active := False;

  if Assigned(FClusterA) then
    FClusterA.Stop;
  if Assigned(FClusterB) then
    FClusterB.Stop;

  if Assigned(FServerA) and FServerA.Active then
    FServerA.Active := False;
  if Assigned(FServerB) and FServerB.Active then
    FServerB.Active := False;
end;

procedure TfrmClusterMultiNode.btnStartClick(Sender: TObject);
begin
  btnStart.Enabled := False;
  lblStatus.Caption := 'Starting cluster...';
  lblStatus.Font.Color := clNavy;

  BuildNodes;

  // ... 1) start both WebSocket server nodes
  FServerA.Active := True;
  Log('Node A WebSocket server started on ws://127.0.0.1:' +
    IntToStr(CS_WS_PORT_A));
  FServerB.Active := True;
  Log('Node B WebSocket server started on ws://127.0.0.1:' +
    IntToStr(CS_WS_PORT_B));

  // ... 2) attach each sgc protocol server to its cluster, then start the mesh
  FClusterA.Attach(FSrvProtoA);
  FClusterB.Attach(FSrvProtoB);
  FClusterA.Start;
  Log('Node A cluster online (mesh, listen :' + IntToStr(CS_CLUSTER_PORT_A) +
    ', peer :' + IntToStr(CS_CLUSTER_PORT_B) + ')');
  FClusterB.Start;
  Log('Node B cluster online (mesh, listen :' + IntToStr(CS_CLUSTER_PORT_B) +
    ', peer :' + IntToStr(CS_CLUSTER_PORT_A) + ')');

  // ... 3) connect both clients (each subscribes to "room1" on connect)
  FClientA.Active := True;
  Log('Client A connecting to Node A (ws://127.0.0.1:' + IntToStr(CS_WS_PORT_A)
    + ')...');
  FClientB.Active := True;
  Log('Client B connecting to Node B (ws://127.0.0.1:' + IntToStr(CS_WS_PORT_B)
    + ')...');

  lblStatus.Caption := 'Cluster running. Publish from A and watch BOTH memos.';
  lblStatus.Font.Color := clNavy;
  btnPublish.Enabled := True;
end;

procedure TfrmClusterMultiNode.DoClusterAConnect(Sender: TObject);
begin
  Log('[cluster] Node A backplane up (NodeId=' + FClusterA.NodeId + ')');
end;

procedure TfrmClusterMultiNode.DoClusterBConnect(Sender: TObject);
begin
  Log('[cluster] Node B backplane up (NodeId=' + FClusterB.NodeId + ')');
end;

procedure TfrmClusterMultiNode.DoClusterAPeerConnected(Sender: TObject;
  const aPeer: string);
begin
  Log('[cluster] Node A peer reachable: ' + aPeer + '  (ConnectedPeerCount=' +
    IntToStr(FClusterA.ConnectedPeerCount) + ')');
end;

procedure TfrmClusterMultiNode.DoClusterBPeerConnected(Sender: TObject;
  const aPeer: string);
begin
  Log('[cluster] Node B peer reachable: ' + aPeer + '  (ConnectedPeerCount=' +
    IntToStr(FClusterB.ConnectedPeerCount) + ')');
end;

```

