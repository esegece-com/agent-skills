# TsgcTURNServer - Example

Extracted from `FTURNServer.pas` in the **35.P2P/03.TURN** demo: the interface `uses` clause, the `TsgcTURNServer` instance declarations and the routines that use them.

API reference: [TsgcTURNServer](../reference/api/TsgcTURNServer.md)
Source demo: `35.P2P/03.TURN` (file `FTURNServer.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, StdCtrls, ExtCtrls,
  // sgc
  sgcBase_Classes, sgcP2P, sgcWebSocket_Types,
  sgcP2P_STUN_Classes, sgcP2P_TURN_Server, sgcSocket_Classes,
  sgcP2P_STUN_Server, sgcP2P_TURN_Classes;

    turn_server: TsgcTURNServer;

procedure TFRMTURNServer.btnStartClick(Sender: TObject);
begin
  if turn_server.Active then
    turn_server.Active := False;

  // only for update memo, production let the value neNoSync
  turn_server.NotifyEvents := neAsynchronous;

  // initialize server
  turn_server.Host := txtHost.Text;
  turn_server.Port := StrToInt(txtPort.Text);
  // bindings
  turn_server.Bindings.Clear;
  With turn_server.Bindings.Add do
  begin
    IP := txtHost.Text;
    Port := StrToInt(txtPort.Text);
  end;
  // stun options
  turn_server.STUNOptions.Authentication.Enabled := False;

  // turn options
  turn_server.TURNOptions.Authentication.Enabled :=
    chkLongTermCredentials.Checked;
  turn_server.TURNOptions.Authentication.LongTermCredentials.Enabled :=
    chkLongTermCredentials.Checked;
  turn_server.TURNOptions.Authentication.LongTermCredentials.Realm :=
    txtRealm.Text;

  turn_server.Active := True;

  DoLog('#start server');
end;

procedure TFRMTURNServer.btnStopClick(Sender: TObject);
begin
  turn_server.Active := False;

  DoLog('#stop server');
end;

procedure TFRMTURNServer.turn_serverSTUNException(Sender: TObject;
  E: Exception);
begin
  DoLog('#exception: ' + E.Message);
end;

procedure TFRMTURNServer.turn_serverSTUNRequestAuthorization(Sender: TObject;
  const aRequest: TsgcSTUN_Message; const aUsername, aRealm: string;
  var Password: string);
begin
  if (aUsername = txtUsername.Text) and
    (aRealm = turn_server.TURNOptions.Authentication.LongTermCredentials.Realm)
  then
    Password := txtPassword.Text;
end;

procedure TFRMTURNServer.turn_serverTURNCreateAllocation(Sender: TObject; const
    aSocket: TsgcSocketConnection; const Allocation: TsgcTURNAllocationItem);
begin
  DoLog('New Allocation: ' + Allocation.RelayIP + ':' +
    IntToStr(Allocation.RelayPort));
end;

```

