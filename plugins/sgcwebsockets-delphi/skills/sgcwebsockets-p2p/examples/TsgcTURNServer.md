# TsgcTURNServer - Example

Extracted from `uRTCConferenceCore.pas` in the **30.WebRTC_Protocol/01.WebRTC/Server** demo: the interface `uses` clause, the `TsgcTURNServer` instance declarations and the routines that use them.

API reference: [TsgcTURNServer](../reference/api/TsgcTURNServer.md)
Source demo: `30.WebRTC_Protocol/01.WebRTC/Server` (file `uRTCConferenceCore.pas`)

```pascal
uses
  Classes, SysUtils, DateUtils,
  // sgc
  sgcBase_Helpers, sgcJSON, sgcWebSocket, sgcWebSocket_Classes,
  sgcWebSocket_Types, sgcWebSocket_Classes_SyncObjs, sgcSocket_Classes,
  sgcP2P, sgcP2P_STUN_Classes, sgcP2P_TURN_Server;

    FTURNServer: TsgcTURNServer;

constructor TsgcRTCConferenceServer.Create;
begin
  inherited;
  FLock := TsgcCriticalSection.Create;
  FMembers := TStringList.Create;
  FMembers.Sorted := True;
  FMembers.Duplicates := dupError;
  FMembers.CaseSensitive := True;
  FMembersById := TStringList.Create;
  FMembersById.Sorted := True;
  FMembersById.Duplicates := dupError;
  FMembersById.CaseSensitive := True;
  FRooms := TStringList.Create;
  FRooms.Sorted := True;
  FRooms.Duplicates := dupError;
  FRooms.CaseSensitive := True;

  FWSPort := CS_RTC_DEFAULT_WS_PORT;
  FWSBindIP := '';
  FTLS := False;
  FTLSCertFile := 'sgc.pem';
  FTLSKeyFile := 'sgc.pem';
  FTURNEnabled := True;
  FTURNPort := CS_RTC_DEFAULT_TURN_PORT;
  FTURNBindIP := '';
  FTURNRelayIP := '';
  FTURNUser := CS_RTC_DEFAULT_TURN_USER;
  FTURNPassword := CS_RTC_DEFAULT_TURN_PASSWORD;
  FTURNRealm := CS_RTC_DEFAULT_TURN_REALM;
  FTURNAuth := True;
  { ephemeral by default: the fixed pair above is a documented demo shortcut,
    not something an unauthenticated client should be handed. The secret is
    regenerated on every run, so the credentials of a previous run are dead
    and nothing has to be configured for the demo to work out of the box }
  FTURNEphemeral := True;
  FTURNSecret := sgcRTCNewId + sgcRTCNewId;
  FTURNCredentialTTL := CS_RTC_DEFAULT_TURN_TTL;
  FPublicHost := '';
  FMaxClients := CS_RTC_DEFAULT_MAX_CLIENTS;
  FMaxRoomMembers := CS_RTC_DEFAULT_MAX_ROOM_MEMBERS;
  FMaxMessageSize := CS_RTC_DEFAULT_MAX_MESSAGE_SIZE;
  FChatRateLimit := CS_RTC_DEFAULT_CHAT_RATE_LIMIT;
  FJoinRateLimit := CS_RTC_DEFAULT_JOIN_RATE_LIMIT;
  FRoomsRateLimit := CS_RTC_DEFAULT_ROOMS_RATE_LIMIT;
  FLogMessages := False;

  FWSServer := TsgcWebSocketHTTPServer.Create(nil);
  FWSServer.NotifyEvents := neNoSync;
  FWSServer.OnConnect := OnWSConnectEvent;
  FWSServer.OnDisconnect := OnWSDisconnectEvent;
  FWSServer.OnMessage := OnWSMessageEvent;
  FWSServer.OnError := OnWSErrorEvent;
  FWSServer.OnException := OnWSExceptionEvent;

  FTURNServer := TsgcTURNServer.Create(nil);
  FTURNServer.NotifyEvents := neNoSync;
  FTURNServer.OnSTUNRequestAuthorization := OnTURNAuthorizationEvent;
  FTURNServer.OnTURNCreateAllocation := OnTURNCreateAllocationEvent;
  FTURNServer.OnTURNDeleteAllocation := OnTURNDeleteAllocationEvent;
  FTURNServer.OnSTUNException := OnTURNExceptionEvent;
end;

destructor TsgcRTCConferenceServer.Destroy;
var
  i: Integer;
begin
  Stop;
  sgcFree(FWSServer);
  sgcFree(FTURNServer);
  for i := 0 to FMembers.Count - 1 do
    FMembers.Objects[i].Free;
  sgcFree(FMembers);
  sgcFree(FMembersById);
  for i := 0 to FRooms.Count - 1 do
    FRooms.Objects[i].Free;
  sgcFree(FRooms);
  sgcFree(FLock);
  inherited;
end;

procedure TsgcRTCConferenceServer.Start;
var
  vHost: string;
begin
  if FActive then
    exit;

  // ... resolve hosts
  vHost := GetLocalIPv4;
  if Trim(FPublicHost) <> '' then
    FAdvertisedHost := Trim(FPublicHost)
  else
    FAdvertisedHost := vHost;
  if Trim(FTURNRelayIP) <> '' then
    FRelayIP := Trim(FTURNRelayIP)
  else
    FRelayIP := vHost;

  // ... websocket signaling server
  FWSServer.Bindings.Clear;
  with FWSServer.Bindings.Add do
  begin
    IP := FWSBindIP;
    Port := FWSPort;
  end;
  FWSServer.Port := FWSPort;
  FWSServer.MaxConnections := FMaxClients;
  FWSServer.MaxMessageSize := FMaxMessageSize;
  FWSServer.SSLOptions.Port := FWSPort;
  FWSServer.SSLOptions.CertFile := FTLSCertFile;
  FWSServer.SSLOptions.KeyFile := FTLSKeyFile;
  FWSServer.SSLOptions.RootCertFile := FTLSCertFile;
  FWSServer.SSL := FTLS;
  FWSServer.Active := True;
  if FTLS then
    DoLog(Format('[ws] listening on wss://%s:%d (TLS %s)',
      [FAdvertisedHost, FWSPort, FTLSCertFile]))
  else
    DoLog(Format('[ws] listening on ws://%s:%d', [FAdvertisedHost, FWSPort]));

  // ... stun/turn server
  if FTURNEnabled then
  begin
    FTURNAllocations := 0;
    FTURNServer.Host := FTURNBindIP;
    FTURNServer.Port := FTURNPort;
    FTURNServer.Bindings.Clear;
    with FTURNServer.Bindings.Add do
    begin
      IP := FTURNBindIP;
      Port := FTURNPort;
    end;
    // stun binding requests are open
    FTURNServer.STUNOptions.Authentication.Enabled := False;
    // turn allocations require long-term credentials
    FTURNServer.TURNOptions.Authentication.Enabled := FTURNAuth;
    FTURNServer.TURNOptions.Authentication.LongTermCredentials.Enabled :=
      FTURNAuth;
    FTURNServer.TURNOptions.Authentication.LongTermCredentials.Realm :=
      FTURNRealm;
    FTURNServer.TURNOptions.Allocation.RelayIP := FRelayIP;
    Try
      FTURNServer.Active := True;
      if FTURNEphemeral then
        DoLog(Format('[turn] listening on udp %s:%d relay %s realm %s, ' +
          'ephemeral credentials (ttl %ds)', [FAdvertisedHost, FTURNPort,
          FRelayIP, FTURNRealm, FTURNCredentialTTL]))
      else
        DoLog(Format('[turn] listening on udp %s:%d relay %s realm %s user ' +
          '%s, FIXED DEMO CREDENTIALS: change them before exposing this port',
          [FAdvertisedHost, FTURNPort, FRelayIP, FTURNRealm, FTURNUser]));
    Except
      On E: Exception do
        DoLog('[turn] cannot start: ' + E.Message);
    End;
  end;

  FActive := True;
end;

procedure TsgcRTCConferenceServer.Stop;
var
  i: Integer;
begin
  if not FActive then
    exit;
  FActive := False;
  Try
    if FTURNServer.Active then
      FTURNServer.Active := False;
  Except
    On E: Exception do
      DoLog('[turn] stop: ' + E.Message);
  End;
  Try
    FWSServer.Active := False;
  Except
    On E: Exception do
      DoLog('[ws] stop: ' + E.Message);
  End;
  FWSServer.Bindings.Clear;
  // ... clear registry
  FLock.Acquire;
  Try
    for i := 0 to FMembers.Count - 1 do
      FMembers.Objects[i].Free;
    FMembers.Clear;
    FMembersById.Clear;
    for i := 0 to FRooms.Count - 1 do
      FRooms.Objects[i].Free;
    FRooms.Clear;
  Finally
    FLock.Release;
  End;
  DoLog('[server] stopped');
end;

```

