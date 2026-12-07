# TsgcUDPCLient - Example

Extracted from `FUDP_Client.pas` in the **35.P2P/01.UDP_Server_Client** demo: the interface `uses` clause, the `TsgcUDPCLient` instance declarations and the routines that use them.

API reference: [TsgcUDPCLient](../reference/api/TsgcUDPCLient.md)
Source demo: `35.P2P/01.UDP_Server_Client` (file `FUDP_Client.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ComCtrls, StdCtrls, ExtCtrls, DateUtils, sgcHTTP_Classes,
  sgcHTTP_JWT_Client, sgcHTTP, sgcBase_Classes, sgcSocket_Classes,
  sgcTCP_Classes, sgcWebSocket_Classes, sgcWebSocket_Classes_Indy,
  sgcWebSocket_Client, sgcWebSocket, sgcHTTP_JWT_Types, sgcUDP_Classes,
  sgcUDP_Client, sgcP2P;

    client: TsgcUDPCLient;

procedure TFRMUDP_Client.btnSendMessageClick(Sender: TObject);
begin
  if txtMessage.Text <> '' then
  begin
    client.Host := txtHost.Text;
    client.Port := StrToInt(txtPort.Text);

    client.DTLS := chkDTLS.Checked;
    client.DTLSOptions.CertFile := txtCertFile.Text;
    client.DTLSOptions.KeyFile := txtKeyFile.Text;
    client.DTLSOptions.RootCertFile := txtRootCertFile.Text;

    client.WriteData(txtMessage.Text);

    txtMessage.Text := '';
  end;
end;

procedure TFRMUDP_Client.clientUDPException(Sender: TObject; Socket:
    TsgcUDPSocket; E: Exception);
begin
  DoLog('#exception: ' + E.message);
end;

procedure TFRMUDP_Client.clientUDPRead(Sender: TObject; Socket:
    TsgcUDPSocket; Bytes: TsgcBytes);
var
  oStream: TStringStream;
begin
  oStream := TStringStream.Create('');
  Try
    oStream.Write(Bytes[0], Length(Bytes));
    DoLog(oStream.DataString);
  Finally
    oStream.Free;
  End;
end;

```

