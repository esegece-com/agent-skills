# TsgcHTTP_JWT_Server - Example

Extracted from `FJWT_Server.pas` in the **20.HTTP_Protocol/05.JWT** demo: the interface `uses` clause, the `TsgcHTTP_JWT_Server` instance declarations and the routines that use them.

API reference: [TsgcHTTP_JWT_Server](../reference/api/TsgcHTTP_JWT_Server.md)
Source demo: `20.HTTP_Protocol/05.JWT` (file `FJWT_Server.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, StrUtils,
  // indy
  IdContext,
  // sgc
  sgcBase_Classes, sgcTCP_Classes, sgcWebSocket_Classes, sgcWebSocket_Types,
  sgcWebSocket_Classes_Indy, sgcWebSocket_Server, sgcWebSocket,
  sgcIdCustomHTTPServer, sgcSocket_Classes, sgcHTTP_Classes, sgcHTTP_JWT_Server,
  sgcHTTP;

    JWTServer: TsgcHTTP_JWT_Server;

procedure TFRMJWTServer.JWTServerJWTAfterValidateToken(Sender: TObject;
    aConnection: TsgcWSConnection; aToken, aHeader, aPayload, aError: string;
    var Valid: Boolean);
begin
  if Valid then
    DoLog('#Valid JWT: ' + aHeader + ' ' + aPayload)
  else
    DoLog('#Invalid JWT: ' + aError);
end;

procedure TFRMJWTServer.JWTServerJWTException(Sender: TObject; aConnection:
    TsgcWSConnection; E: Exception);
begin
  DoLog('#exception: ' + E.Message);
end;

```

