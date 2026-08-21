# TsgcHTTP_JWT_Client - Example

Extracted from `FJWT_Client.pas` in the **20.HTTP_Protocol/05.JWT** demo: the interface `uses` clause, the `TsgcHTTP_JWT_Client` instance declarations and the routines that use them.

API reference: [TsgcHTTP_JWT_Client](../reference/api/TsgcHTTP_JWT_Client.md)
Source demo: `20.HTTP_Protocol/05.JWT` (file `FJWT_Client.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ComCtrls, StdCtrls, ExtCtrls, DateUtils, sgcHTTP_Classes,
  sgcHTTP_JWT_Client, sgcHTTP, sgcBase_Classes, sgcSocket_Classes,
  sgcTCP_Classes, sgcWebSocket_Classes, sgcWebSocket_Classes_Indy,
  sgcWebSocket_Client, sgcWebSocket, sgcHTTP_JWT_Types;

    JWTClient: TsgcHTTP_JWT_Client;

procedure TFRMJWT_Client.btnOpenWebSocketClick(Sender: TObject);
begin
  WSClient.Host := '127.0.0.1';
  WSClient.Port := 5430;

  JWTClient.JWTOptions.Header.alg := TsgcHTTP_JWT_Algorithm(cboAlgorithm.ItemIndex + 1);
  JWTClient.JWTOptions.Payload.iss := txtIssuer.Text;
  JWTClient.JWTOptions.Payload.iat := StrToInt(GetDateTimeUnix(Now, False));
  JWTClient.JWTOptions.Payload.nbf := StrToInt(GetDateTimeUnix(dateValidFrom.Date + timeValidFrom.Time, False));
  JWTClient.JWTOptions.Payload.exp := StrToInt(GetDateTimeUnix(dateExpiration.Date + timeExpiration.Time, False));

  WSClient.Authentication.Enabled := True;
  WSClient.Authentication.URL.Enabled := False;
  WSClient.Authentication.Token.Enabled := True;
  WSClient.Authentication.Token.JWT := JWTClient;

  WSClient.Active := True;
end;

```

