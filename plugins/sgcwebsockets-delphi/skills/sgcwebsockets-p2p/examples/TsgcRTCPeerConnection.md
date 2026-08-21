# TsgcRTCPeerConnection - Example

Extracted from `fRTCPeerConnection.pas` in the **35.P2P/05.RTCPeerConnection** demo: the interface `uses` clause, the `TsgcRTCPeerConnection` instance declarations and the routines that use them.

API reference: [TsgcRTCPeerConnection](../reference/api/TsgcRTCPeerConnection.md)
Source demo: `35.P2P/05.RTCPeerConnection` (file `fRTCPeerConnection.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, sgcBase_Classes,
  sgcP2P, sgcWebSocket_Classes, sgcP2P_RTCPeerConnection, sgcP2P_ICE_Classes,
  sgcP2P_ICE_Client;

    sgcRTCPeerConnection: TsgcRTCPeerConnection;

procedure TFRMICE_Client.btnGatherCandidatesClick(Sender: TObject);
begin
  btnSend.Enabled := False;

  sgcRTCPeerConnection.RTCOptions.WebSocket.Host := txtWebSocketHost.Text;
  sgcRTCPeerConnection.RTCOptions.WebSocket.Port := StrToInt(txtWebSocketPort.Text);
  sgcRTCPeerConnection.RTCOptions.WebSocket.Channel := txtWebSocketChannel.Text;
  sgcRTCPeerConnection.RTCOptions.WebSocket.TLS := chkWebSocketSSL.Checked;

  sgcRTCPeerConnection.RTCOptions.ICE.Host := txtICEHost.Text;
  sgcRTCPeerConnection.RTCOptions.ICE.Port := StrToInt(txtICEPort.Text);
  sgcRTCPeerConnection.RTCOptions.ICE.Username := txtICEUsername.Text;
  sgcRTCPeerConnection.RTCOptions.ICE.Password := txtICEPassword.Text;

  sgcRTCPeerConnection.RTCOptions.DTLS := chkDTLS.Checked;
  sgcRTCPeerConnection.RTCOptions.DTLSOptions.CertFile := txtCertFile.text;
  sgcRTCPeerConnection.RTCOptions.DTLSOptions.KeyFile := txtKeyFile.text;

  sgcRTCPeerConnection.GatherCandidates;
end;

procedure TFRMICE_Client.btnSendClick(Sender: TObject);
begin
  if txtMessage.Text <> '' then
  begin
    sgcRTCPeerConnection.WriteData(txtMessage.Text);
    txtMessage.Text := '';
  end
  else
    raise Exception.Create('Message is empty!');
end;

procedure TFRMICE_Client.sgcRTCPeerConnectionRTCCandidatePairFailed(Sender:
    TObject; const aCandidatePair: TsgcICE_CandidatePair; const aReason:
    string);
begin
//  DoLog('#CandidatePair Failed: ' + aReason);
end;

procedure TFRMICE_Client.sgcRTCPeerConnectionRTCCandidatePairNominated(Sender:
    TObject; const aCandidatePair: TsgcICE_CandidatePair; var Accept: Boolean);
begin
//  DoLog('#CandidatePair Nominated: ' + aCandidatePair.Local.AsString + ' ' + aCandidatePair.Remote.AsString);
end;

procedure TFRMICE_Client.sgcRTCPeerConnectionRTCConnect(Sender: TObject; const
    aCandidatePair: TsgcICE_CandidatePair);
begin
  btnSend.Enabled := True;

  DoLog('#RTC Connect: ' + aCandidatePair.Local.AsString + ' ' + aCandidatePair.Remote.AsString);
end;

procedure TFRMICE_Client.sgcRTCPeerConnectionRTCException(Sender: TObject; E:
    Exception);
begin
  DoLog('#exception: ' + E.Message);
end;

procedure TFRMICE_Client.sgcRTCPeerConnectionRTCLocalCandidate(Sender: TObject;
    const aCandidate: string; var Accept: Boolean);
begin
  DoLog('#Local Candidate: ' + aCandidate);
  Accept := Pos('relay', aCandidate) > 0;
end;

procedure TFRMICE_Client.sgcRTCPeerConnectionRTCLocalDescription(Sender:
    TObject; var LocalDescription: string);
begin
  DoLog('#Local Description: ' + LocalDescription);
end;

procedure TFRMICE_Client.sgcRTCPeerConnectionRTCMessage(Sender: TObject; const
    aBytes: TArray<System.Byte>);
begin
  DoLog('#RTC: ' + TEncoding.UTF8.GetString(aBytes));
end;

procedure TFRMICE_Client.sgcRTCPeerConnectionRTCRemoteCandidate(Sender:
    TObject; const aCandidate: string; var Accept: Boolean);
begin
  DoLog('#Remote Candidate: ' + aCandidate);
end;

procedure TFRMICE_Client.sgcRTCPeerConnectionRTCRemoteDescription(Sender:
    TObject; const aRemoteDescription: string);
begin
  DoLog('#Remote Description: ' + aRemoteDescription);
end;

procedure TFRMICE_Client.sgcRTCPeerConnectionRTCWebSocketConnect(Sender: TObject;
    Connection: TsgcWSConnection);
begin
  DoLog('#WebSocket Connected');
end;

procedure TFRMICE_Client.sgcRTCPeerConnectionRTCWebSocketDisconnect(Sender:
    TObject; Connection: TsgcWSConnection; Code: Integer);
begin
  DoLog('#WebSocket Disconnected');
end;

procedure TFRMICE_Client.sgcRTCPeerConnectionRTCWebSocketRemoteDisconnect(
    Sender: TObject; Connection: TsgcWSConnection; var aDisconnect: Boolean);
begin
  DoLog('#Remote Peer Disconnected');
end;

```

