# TsgcUDPServer - Example

Extracted from `FUDP_Server.pas` in the **35.P2P/01.UDP_Server_Client** demo: the interface `uses` clause, the `TsgcUDPServer` instance declarations and the routines that use them.

API reference: [TsgcUDPServer](../reference/api/TsgcUDPServer.md)
Source demo: `35.P2P/01.UDP_Server_Client` (file `FUDP_Server.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, StrUtils,
  // sgc
  sgcWebSocket, sgcUDP_Classes, sgcUDP_Server, sgcBase_Classes,
  sgcSocket_Classes, sgcP2P;

    server: TsgcUDPServer;

procedure TFRMUDPServer.btnStartClick(Sender: TObject);
begin
  // ... bindings
  server.Port := StrToInt(txtDefaultPort.Text);
  server.Bindings.Clear;
  With server.Bindings.Add do
  begin
    Port := StrToInt(txtDefaultPort.Text);
    IP := txtHost.Text;
  end;

  // ... dtls
  server.DTLS := chkDTLS.Checked;
  server.DTLSOptions.CertFile := txtCertFile.Text;
  server.DTLSOptions.KeyFile := txtKeyFile.Text;
  server.DTLSOptions.RootCertFile := txtRootCertFile.Text;

  // ... active
  server.Active := True;
end;

procedure TFRMUDPServer.btnStopClick(Sender: TObject);
begin
  server.Active := False;
end;

procedure TFRMUDPServer.serverShutdown(Sender: TObject);
begin
  DoLog('#Server Stopped: ' + txtHost.Text + ':' + txtDefaultPort.Text);
end;

procedure TFRMUDPServer.serverStartup(Sender: TObject);
begin
  DoLog('#Server Started: ' + txtHost.Text + ':' + txtDefaultPort.Text);
end;

procedure TFRMUDPServer.serverUDPException(Sender: TObject;
  Socket: TsgcUDPSocket; E: Exception);
begin
  DoLog('#exception: ' + E.Message);
end;

procedure TFRMUDPServer.serverUDPRead(Sender: TObject; Socket: TsgcUDPSocket;
  Bytes: TsgcBytes);
var
  oStream: TStringStream;
begin
  oStream := TStringStream.Create('');
  Try
    oStream.Write(Bytes[0], Length(Bytes));
    DoLog(oStream.DataString);
    // echo the message
    Socket.WriteData(TBytes(Bytes));
  Finally
    oStream.Free;
  End;
end;

```

