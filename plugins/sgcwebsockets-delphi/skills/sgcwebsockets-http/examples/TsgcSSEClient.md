# TsgcSSEClient - Example

Extracted from `FSSEClientComponent.pas` in the **20.HTTP_Protocol/17.SSE_Client_Component** demo: the interface `uses` clause, the `TsgcSSEClient` instance declarations and the routines that use them.

API reference: [TsgcSSEClient](../reference/api/TsgcSSEClient.md)
Source demo: `20.HTTP_Protocol/17.SSE_Client_Component` (file `FSSEClientComponent.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, SyncObjs,
  // indy
  sgcIdContext, sgcIdTCPServer,
  // sgc
  sgcWebSocket_Types, sgcHTTP, sgcHTTP_SSE_Client;

    FSSE: TsgcSSEClient;

procedure TFRMSSEClientComponent.FormCreate(Sender: TObject);
begin
  FLock := TCriticalSection.Create;
  FPending := TStringList.Create;
  FServerLastEventIds := TStringList.Create;
  FEventIds := TStringList.Create;

  FServer := TIdTCPServer.Create(nil);
  FServer.OnExecute := OnServerExecuteEvent;

  FSSE := TsgcSSEClient.Create(nil);
  // ... events are queued to the main thread, safe to update the UI
  FSSE.NotifyEvents := neAsynchronous;
  FSSE.OnOpen := OnSSEOpenEvent;
  FSSE.OnEvent := OnSSEEventEvent;
  FSSE.OnError := OnSSEErrorEvent;
  FSSE.OnReconnect := OnSSEReconnectEvent;
  FSSE.OnClose := OnSSECloseEvent;

  FSelfTest := FindCmdLineSwitch('selftest', ['/', '-'], True);
  if FSelfTest then
  begin
    FSelfTestStage := 0;
    FSelfTestStart := GetTickCount;
    FSelfTestLog := ExtractFilePath(ParamStr(0)) + 'selftest_log.txt';
    DeleteFile(FSelfTestLog);
  end;
end;

procedure TFRMSSEClientComponent.FormDestroy(Sender: TObject);
begin
  tmrUI.Enabled := False;
  FSSE.OnOpen := nil;
  FSSE.OnEvent := nil;
  FSSE.OnError := nil;
  FSSE.OnReconnect := nil;
  FSSE.OnClose := nil;
  FSSE.Close;
  FreeAndNil(FSSE);
  DoStopServer;
  FreeAndNil(FServer);
  FreeAndNil(FEventIds);
  FreeAndNil(FServerLastEventIds);
  FreeAndNil(FPending);
  FreeAndNil(FLock);
end;

procedure TFRMSSEClientComponent.btnOpenClick(Sender: TObject);
begin
  FSSE.URL := edtURL.Text;
  // ... an id set before Open is sent as Last-Event-ID, the server resumes
  FSSE.LastEventId := edtLastEventId.Text;
  FSSE.ReconnectOptions.Enabled := True;
  FSSE.ReconnectOptions.Interval := StrToIntDef(edtInterval.Text, 3000);
  FSSE.ReconnectOptions.Backoff := chkBackoff.Checked;
  FSSE.ReconnectOptions.BackoffMultiplier := 2;
  FSSE.ReconnectOptions.MaxInterval := 30000;
  FSSE.Open;
end;

procedure TFRMSSEClientComponent.btnCloseClick(Sender: TObject);
begin
  FSSE.Close;
end;

procedure TFRMSSEClientComponent.OnSSEReconnectEvent(Sender: TObject;
  aAttempt: Integer; var aDelay: Integer; var aCancel: Boolean);
var
  vId: string;
begin
  // ... fired on the worker thread, only the thread safe log is used here
  vId := FSSE.LastEventId;
  DoLog('Reconnect attempt=' + IntToStr(aAttempt) + ' delay=' + IntToStr(aDelay)
    + 'ms Last-Event-ID=' + vId);
  FLock.Acquire;
  Try
    Inc(FReconnects);
    FLastIdAtReconnect := vId;
  Finally
    FLock.Release;
  End;
end;

procedure TFRMSSEClientComponent.OnSSECloseEvent(Sender: TObject);
begin
  DoLog('Close, LastEventId=' + FSSE.LastEventId);
  // ... keep the id, a later Open resumes from it
  edtLastEventId.Text := FSSE.LastEventId;
end;

procedure TFRMSSEClientComponent.tmrUITimer(Sender: TObject);
begin
  lblReadyState.Caption := ReadyStateToStr(FSSE.ReadyState);
  btnServerStart.Enabled := not FServer.Active;
  btnServerStop.Enabled := FServer.Active;
  btnDrop.Enabled := FServer.Active;
  DoFlushLog;
  if FSelfTest then
    DoSelfTestStep;
end;

procedure TFRMSSEClientComponent.DoSelfTestStep;
var
  vCount: Integer;
begin
  if GetTickCount - FSelfTestStart > CS_SELFTEST_TIMEOUT then
  begin
    DoSelfTestFinish('timeout at stage ' + IntToStr(FSelfTestStage));
    exit;
  end;
  FLock.Acquire;
  Try
    vCount := FEventIds.Count;
  Finally
    FLock.Release;
  End;
  case FSelfTestStage of
    0:
      begin
        DoStartServer;
        btnOpenClick(nil);
        FSelfTestStage := 1;
      end;
    1:
      if vCount >= CS_EVENTS_BEFORE_DROP then
      begin
        btnDropClick(nil);
        FSelfTestStage := 2;
      end;
    2:
      if (vCount >= CS_EVENTS_TOTAL) and (FReconnects > 0) then
      begin
        FSSE.Close;
        FSelfTestStage := 3;
        DoSelfTestFinish('');
      end;
  end;
end;

```

