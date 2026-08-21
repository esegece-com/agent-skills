# TsgcWSPServer_WAMP - Example

Extracted from `uServerWAMP.pas` in the **02.WebSocket_Protocols/04.WAMP_Protocol** demo: the interface `uses` clause, the `TsgcWSPServer_WAMP` instance declarations and the routines that use them.

API reference: [TsgcWSPServer_WAMP](../reference/api/TsgcWSPServer_WAMP.md)
Source demo: `02.WebSocket_Protocols/04.WAMP_Protocol` (file `uServerWAMP.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, sgcWebSocket_Classes, sgcWebSocket_Server, sgcWebSocket, StdCtrls,
  ExtCtrls, IdContext, IdCustomHTTPServer, HTTPApp, HTTPProd,
  sgcWebSocket_Protocol_Base_Server, sgcWebSocket_Protocol_WAMP_Server,
  sgcWebSocket_Protocols, sgcWebSocket_Classes_Indy, sgcBase_Classes,
  sgcTCP_Classes;

    WSPWAMP: TsgcWSPServer_WAMP;
    FProtocol: TsgcWSPServer_WAMP;

procedure TfrmServerWAMP.DoCall(const CallId, ProcURI, Arguments: string);
var
  vInteger: Integer;
  oThread: TTimerThread;
begin
  if ProcURI = 'sgc:calculate' then
  begin
    TryStrToInt(Arguments, vInteger);
    WSPWAMP.CallResult(CallId, IntToStr(vInteger * 50));
  end
  else if ProcURI = 'sgc:timer' then
  begin
    oThread := TTimerThread.Create(True);
    oThread.FreeOnTerminate := True;
    oThread.CallId := CallId;
    oThread.Protocol := WSPWAMP;
    oThread.Start;
  end
  else
    WSPWAMP.CallError(CallId, ProcURI, 'Call method not found!');
end;

procedure TfrmServerWAMP.WSPWAMPBeforeCancelCall(Connection: TsgcWSConnection;
    const CallId: string; var Cancel: Boolean);
begin
  memoLog.Lines.Add('Cancel Call: ' + CallId);
end;

procedure TfrmServerWAMP.WSPWAMPCall(Connection: TsgcWSConnection; const
    CallId, ProcUri, Arguments: string);
begin
  memoLog.Lines.Add('Call: ' + CallId + ' - ' + ProcUri + ' - ' + Arguments);

  // ... process remote call
  DoCall(CallId, ProcURI, Arguments);
end;

procedure TfrmServerWAMP.WSPWAMPConnect(Connection: TsgcWSConnection);
begin
  memoLog.Lines.Add('Connected: ' + Connection.IP);
end;

procedure TfrmServerWAMP.WSPWAMPDisconnect(Connection: TsgcWSConnection; Code:
    Integer);
begin
  memoLog.Lines.Add('Disconnected (' + IntToStr(Code) + '): ' + Connection.IP);
end;

procedure TfrmServerWAMP.WSPWAMPError(Connection: TsgcWSConnection; const
    Error: string);
begin
  memoLog.Lines.Add('Error: ' + Connection.IP + ' - ' + Error);
end;

procedure TfrmServerWAMP.WSPWAMPMessage(Connection: TsgcWSConnection; const
    Text: string);
begin
  memoLog.Lines.Add(Connection.IP + ':' + Text);
end;

procedure TfrmServerWAMP.WSPWAMPPrefix(Connection: TsgcWSConnection; const Key,
    Value: string);
begin
  memoLog.Lines.Add('Prefix: ' + Key + ' - ' + Value);
end;

procedure TfrmServerWAMP.WSPWAMPSubscription(Connection: TsgcWSConnection;
    const Subscription: string);
begin
  memoLog.Lines.Add('Subscribe: ' + Subscription);
end;

procedure TfrmServerWAMP.WSPWAMPUnSubscription(Connection: TsgcWSConnection;
    const Subscription: string);
begin
  memoLog.Lines.Add('UnSubscribe: ' + Subscription);
end;

```

