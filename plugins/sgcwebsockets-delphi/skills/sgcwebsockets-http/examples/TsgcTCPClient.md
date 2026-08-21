# TsgcTCPClient - Example

Extracted from `uClientAMQP.pas` in the **02.WebSocket_Protocols/10.AMQP_Client** demo: the interface `uses` clause, the `TsgcTCPClient` instance declarations and the routines that use them.

API reference: [TsgcTCPClient](../reference/api/TsgcTCPClient.md)
Source demo: `02.WebSocket_Protocols/10.AMQP_Client` (file `uClientAMQP.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ComCtrls, Menus, StdCtrls, ExtCtrls,
  sgcWebSocket_Protocol_Base_Client, sgcWebSocket_Classes,
  sgcTCP_Client_WS,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_Protocol_AMQP_Client, sgcAMQP_Classes, sgcBase_Classes,
  sgcSocket_Classes, sgcTCP_Classes, sgcWebSocket_Classes_SyncObjs;

    WSClient: TsgcTCPClient;

procedure TfrmClientAMQP.btnStartClick(Sender: TObject);
begin
  WSClient.NotifyEvents := neNoSync;

  if chkTLS.checked then
    WSClient.Port := StrToInt(txtSSLPort.text)
  else
    WSClient.Port := StrToInt(txtDefaultPort.text);
  WSClient.Host := txtHost.text;

  WSClient.TLS := chkTLS.checked;

  WSClient.Proxy.Enabled := chkProxy.checked;
  WSClient.Proxy.Username := txtProxyUsername.text;
  WSClient.Proxy.Password := txtProxyPassword.text;
  WSClient.Proxy.Host := txtProxyHost.text;
  if txtProxyPort.text <> '' then
    WSClient.Proxy.Port := StrToInt(txtProxyPort.text);

  // ... active
  WSClient.Active := True;
  if WSClient.Active then
    pnlClientOptions.Enabled := False;
end;

procedure TfrmClientAMQP.btnStopClick(Sender: TObject);
begin
  WSClient.Active := False;

  if not WSClient.Active then
    pnlClientOptions.Enabled := True;
end;

procedure TfrmClientAMQP.WSClientException(Connection: TsgcWSConnection;
E: Exception);
begin
  DoLog('#exception:' + E.Message);
end;

```

