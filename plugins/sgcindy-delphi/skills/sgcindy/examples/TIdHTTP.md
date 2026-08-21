# TIdHTTP - Example

Extracted from `FHttpClient.pas` in the **HttpClient** demo: the interface `uses` clause, the `TIdHTTP` instance declarations and the routines that use them.

API reference: [TIdHTTP](../reference/api/TIdHTTP.md)
Source demo: `HttpClient` (file `FHttpClient.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, IdBaseComponent, IdComponent, IdTCPConnection, IdTCPClient,
  IdHTTP, IdIOHandler, IdIOHandlerSocket, IdIOHandlerStack, IdSSL,
  IdSSLOpenSSL, IdSSLOpenSSLHeaders, StdCtrls;

    IdHTTP1: TIdHTTP;

procedure TFRMHttpClient.btnGoToClick(Sender: TObject);
var
  oStream: TStringStream;
begin
  case cboOpenSSLAPI.ItemIndex of
    0:
      begin
        IdSSLIOHandlerSocketOpenSSL1.SSLOptions.APIVersion := sslvAPI_1_0;
        IdSSLIOHandlerSocketOpenSSL1.SSLOptions.Method := sslvTLSv1_2;
      end;
    1:
      begin
        IdSSLIOHandlerSocketOpenSSL1.SSLOptions.APIVersion := sslvAPI_1_1;
        IdSSLIOHandlerSocketOpenSSL1.SSLOptions.Method := sslvTLSv1_3;
      end;
    2:
      begin
        IdSSLIOHandlerSocketOpenSSL1.SSLOptions.APIVersion := sslvAPI_3_0;
        IdSSLIOHandlerSocketOpenSSL1.SSLOptions.Method := sslvTLSv1_3;
      end;
  end;

  oStream := TStringStream.Create('');
  Try
    IdHTTP1.Get(txtURL.Text, oStream);
    btnGoTo.Enabled := False;
  Finally
    FreeAndNil(oStream);
  End;
end;

```

