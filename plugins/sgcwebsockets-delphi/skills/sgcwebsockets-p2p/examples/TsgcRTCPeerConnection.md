# TsgcRTCPeerConnection - Example

Extracted from `uRTCPeer.pas` in the **30.WebRTC_Protocol/01.WebRTC/Client** demo: the interface `uses` clause, the `TsgcRTCPeerConnection` instance declarations and the routines that use them.

API reference: [TsgcRTCPeerConnection](../reference/api/TsgcRTCPeerConnection.md)
Source demo: `30.WebRTC_Protocol/01.WebRTC/Client` (file `uRTCPeer.pas`)

```pascal
uses
  Classes, SysUtils, SyncObjs, System.Hash,
  // sgc
  sgcBase_Helpers, sgcJSON, sgcP2P_Codec_Types, sgcP2P_Codec_G711,
  sgcP2P_Video_Frame,
  sgcP2P_MediaRenderer, sgcP2P_DataChannel, sgcP2P_DataChannel_Types,
{$IFDEF RTC_API_READY}
  sgcP2P, sgcP2P_RTCPeerConnection, sgcP2P_RTC_Media, sgcP2P_RTP_Types,
  sgcWebSocket_Types,
  sgcP2P_Video_Session, sgcP2P_SDP_Types, sgcP2P_SDP_Parser,
{$ENDIF}
  uRTCSignaling, uRTCMedia;

    FPC: TsgcRTCPeerConnection;

destructor TRTCPeer.Destroy;
begin
  // from here on every closure that is still queued must skip its body
  if Assigned(FAlive) then
    FAlive.Dispose;
  // Close cancels the file sender thread and waits for it, so nothing is
  // still using the data channels when the peer connection is freed below
  Close;
{$IFDEF RTC_API_READY}
  sgcFree(FPC);
{$ENDIF}
  if Assigned(FAudioRenderer) then
  begin
    Try
      FAudioRenderer.Stop;
    Except
    End;
    sgcFree(FAudioRenderer);
  end;
  sgcFree(FRecvStream);
  sgcFree(FLock);
  sgcFree(FFileLock);
  inherited;
end;

procedure TRTCPeer.CreatePeerConnection;
var
  i: Integer;
  vUrl, vHost: string;
  vPort: Integer;
  vTurn: Boolean;

  procedure ParseUrl(const aUrl: string; out aHost: string;
    out aPort: Integer);
  var
    vText: string;
    vPos: Integer;
  begin
    // stun:host:port | turn:host:port?transport=udp
    vText := aUrl;
    vPos := Pos(':', vText);
    if vPos > 0 then
      vText := Copy(vText, vPos + 1, MaxInt);
    vPos := Pos('?', vText);
    if vPos > 0 then
      vText := Copy(vText, 1, vPos - 1);
    vPos := LastDelimiter(':', vText);
    aPort := 3478;
    if vPos > 0 then
    begin
      aPort := StrToIntDef(Copy(vText, vPos + 1, MaxInt), 3478);
      vText := Copy(vText, 1, vPos - 1);
    end;
    aHost := vText;
  end;

begin
  if Assigned(FPC) then
    exit;
  FPC := TsgcRTCPeerConnection.Create(nil);
  FPC.RTCOptions.DTLSOptions.IOHandler := iohNativeTLS;
  // first turn: entry wins, else the stun: entry without credentials
  vTurn := False;
  for i := 0 to Length(FIce) - 1 do
  begin
    vUrl := LowerCase(FIce[i].Urls);
    if Copy(vUrl, 1, 5) = 'turn:' then
    begin
      ParseUrl(FIce[i].Urls, vHost, vPort);
      FPC.RTCOptions.ICE.Host := vHost;
      FPC.RTCOptions.ICE.Port := vPort;
      FPC.RTCOptions.ICE.Username := FIce[i].Username;
      FPC.RTCOptions.ICE.Password := FIce[i].Credential;
      vTurn := True;
      break;
    end;
  end;
  if not vTurn then
  begin
    for i := 0 to Length(FIce) - 1 do
    begin
      vUrl := LowerCase(FIce[i].Urls);
      if Copy(vUrl, 1, 5) = 'stun:' then
      begin
        ParseUrl(FIce[i].Urls, vHost, vPort);
        FPC.RTCOptions.ICE.Host := vHost;
        FPC.RTCOptions.ICE.Port := vPort;
        FPC.RTCOptions.ICE.Username := '';
        FPC.RTCOptions.ICE.Password := '';
        break;
      end;
    end;
  end;
  FPC.TrickleICE := False;
  FPC.OnLocalDescription := OnPCLocalDescription;
  FPC.OnIceCandidate := OnPCIceCandidate;
  FPC.OnConnectionStateChange := OnPCConnectionStateChange;
  FPC.OnDataChannel := OnPCDataChannel;
  FPC.OnTrack := OnPCTrack;
  FPC.OnError := OnPCError;
  Log('peer connection created, ICE ' + FPC.RTCOptions.ICE.Host + ':' +
    IntToStr(FPC.RTCOptions.ICE.Port));
end;

procedure TRTCPeer.AddLocalTracks(const aVideoCodecs: array of TsgcCodecType);
var
  i: Integer;
  oTrack: TsgcRTCTrack;
  vNames: string;
begin
  // same order on both sides: audio, then video
  FAudioTrack := FPC.AddTrack(rtctkAudio, FAudioCodec);
  if Assigned(FAudioTrack) then
    FAudioTrack.Enabled := FAudioEnabled;
  SetLength(FVideoTracks, 0);
  vNames := '';
  for i := 0 to Length(aVideoCodecs) - 1 do
  begin
    oTrack := nil;
    Try
      oTrack := FPC.AddTrack(rtctkVideo, aVideoCodecs[i]);
    Except
      On E: Exception do
        Log('video track ' + sgcCodecTypeToName(aVideoCodecs[i]) +
          ' not added: ' + E.Message);
    End;
    if not Assigned(oTrack) then
      Continue;
    oTrack.Enabled := FVideoEnabled;
    // the frames of this peer are encoded by the shared encoder of the local
    // media, so a PLI / FIR from this peer has to reach that encoder and not
    // the (unused) encoder of the track
    if Assigned(oTrack.VideoSession) then
      oTrack.VideoSession.OnKeyFrameRequest := OnPCKeyFrameRequest;
    SetLength(FVideoTracks, Length(FVideoTracks) + 1);
    FVideoTracks[Length(FVideoTracks) - 1] := oTrack;
    if vNames <> '' then
      vNames := vNames + ' + ';
    vNames := vNames + sgcCodecTypeToName(oTrack.Codec);
  end;
  if Length(FVideoTracks) > 0 then
  begin
    FVideoTrack := FVideoTracks[0];
    FVideoCodec := FVideoTrack.Codec;
  end
  else
    FVideoTrack := nil;
  Log('local tracks: audio ' + sgcCodecTypeToName(FAudioCodec) + ', video ' +
    vNames);
end;

procedure TRTCPeer.CreateOffer;
begin
  FIsOfferer := True;
{$IFDEF RTC_API_READY}
  Try
    CreatePeerConnection;
    // offerer creates the channels before the offer
    WireChannel(FPC.CreateDataChannel(CS_RTC_DC_CHAT));
    WireChannel(FPC.CreateDataChannel(CS_RTC_DC_FILE));
    // one video m-line per codec this machine can really encode and decode
    AddLocalTracks(LocalVideoCodecs);
    SetState(rpsConnecting);
    FPC.CreateOffer;
  Except
    On E: Exception do
    begin
      FLastError := E.Message;
      Log('CreateOffer failed: ' + E.Message);
      SetState(rpsFailed);
    end;
  End;
{$ELSE}
  Log('RTC API not available: peer connection stubbed');
  SetState(rpsFailed);
{$ENDIF}
end;

procedure TRTCPeer.HandleOffer(const aSdp: string);
{$IFDEF RTC_API_READY}
var
  vVideo: TsgcCodecType;
{$ENDIF}
begin
  FIsOfferer := False;
  Log('remote offer received (' + IntToStr(Length(aSdp)) + ' chars)');
{$IFDEF RTC_API_READY}
  Try
    CreatePeerConnection;
    { RFC 3264 section 6: the answer may only use codecs the offer listed. The
      codecs are therefore read from the offer BEFORE the tracks are added,
      the default of this machine is not a choice we are free to make here:
      a track added with a codec the offer does not carry gets no m-line and
      no SSRC in the answer, and the peer would simply never see this video }
    FAudioCodec := SelectCodecFromOffer(aSdp, rtctkAudio, FAudioCodec);
    vVideo := SelectCodecFromOffer(aSdp, rtctkVideo, FVideoCodec);
    AddLocalTracks([vVideo]);
    SetState(rpsConnecting);
    FPC.SetRemoteDescription('offer', aSdp);
    FPC.CreateAnswer;
    // the mids are assigned by the remote description: check them now
    CheckNegotiatedAudioTrack;
    SelectNegotiatedVideoTrack;
  Except
    On E: Exception do
    begin
      FLastError := E.Message;
      Log('HandleOffer failed: ' + E.Message);
      SetState(rpsFailed);
    end;
  End;
{$ELSE}
  Log('RTC API not available: peer connection stubbed');
  SetState(rpsFailed);
{$ENDIF}
end;

procedure TRTCPeer.HandleAnswer(const aSdp: string);
begin
  Log('remote answer received (' + IntToStr(Length(aSdp)) + ' chars)');
{$IFDEF RTC_API_READY}
  if not Assigned(FPC) then
    exit;
  Try
    FPC.SetRemoteDescription('answer', aSdp);
    // the answer says which of the offered m-lines survived
    CheckNegotiatedAudioTrack;
    SelectNegotiatedVideoTrack;
  Except
    On E: Exception do
    begin
      FLastError := E.Message;
      Log('HandleAnswer failed: ' + E.Message);
      SetState(rpsFailed);
    end;
  End;
{$ENDIF}
end;

procedure TRTCPeer.AddRemoteCandidate(const aCandidate, aSdpMid: string;
  aSdpMLineIndex: Integer);
begin
{$IFDEF RTC_API_READY}
  if not Assigned(FPC) then
    exit;
  if aCandidate = '' then
    exit;
  Try
    FPC.AddIceCandidate(aCandidate, aSdpMid, aSdpMLineIndex);
  Except
    On E: Exception do
      Log('AddIceCandidate failed: ' + E.Message);
  End;
{$ENDIF}
end;

{ ... truncated, see the full demo at 30.WebRTC_Protocol/01.WebRTC/Client/uRTCPeer.pas }
```

