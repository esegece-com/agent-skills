# TsgcWSPServer_E2EE - Example

Extracted from `uServerE2EE.pas` in the **02.WebSocket_Protocols/12.E2EE** demo: the interface `uses` clause, the `TsgcWSPServer_E2EE` instance declarations and the routines that use them.

API reference: [TsgcWSPServer_E2EE](../reference/api/TsgcWSPServer_E2EE.md)
Source demo: `02.WebSocket_Protocols/12.E2EE` (file `uServerE2EE.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, sgcWebSocket_Classes, sgcWebSocket_Server, sgcWebSocket, StdCtrls,
  ExtCtrls, IdContext, IdCustomHTTPServer, HTTPApp, HTTPProd,
  sgcWebSocket_Classes_Indy, sgcBase_Classes, sgcSocket_Classes, sgcTCP_Classes,
  sgcWebSocket_Types, sgcWebSocket_Protocol_Base_Server,
  sgcWebSocket_Protocols, sgcWebSocket_Protocol_E2EE_Server;

    WSPE2EE: TsgcWSPServer_E2EE;

procedure TfrmServerE2EE.WSPE2EEE2EEMessageIn(Sender: TObject; const aText:
    string);
begin
  DoLog('<-- ' + aText);
end;

procedure TfrmServerE2EE.WSPE2EEE2EEMessageOut(Sender: TObject; const aText:
    string);
begin
  DoLog('--> ' + aText);
end;

```

