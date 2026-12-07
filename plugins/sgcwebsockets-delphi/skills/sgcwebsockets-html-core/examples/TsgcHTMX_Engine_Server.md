# TsgcHTMX_Engine_Server - Example

Extracted from `sgcAdmin_Server.pas` in the **60.HTML/01.RunTime/02.AdminCRUD** demo: the interface `uses` clause, the `TsgcHTMX_Engine_Server` instance declarations and the routines that use them.

API reference: [TsgcHTMX_Engine_Server](../reference/api/TsgcHTMX_Engine_Server.md)
Source demo: `60.HTML/01.RunTime/02.AdminCRUD` (file `sgcAdmin_Server.pas`)

```pascal
uses
  System.SysUtils, System.Classes, System.Generics.Collections, System.StrUtils,
{$IFDEF SGC_EDT_PRO}
  // sgc HTTP
  sgcWebSocket_Server, sgcWebSocket_Classes,
{$IFDEF SGC_INDY}
  sgcIdContext, sgcIdCustomHTTPServer,
{$ELSE}
  IdContext, IdCustomHTTPServer,
{$ENDIF}
{$ELSE}
{$IFDEF SGC_CUSTOM_INDY}
  sgcIdContext, sgcIdCustomHTTPServer, sgcIdHTTPServer,
{$ELSE}
  IdHTTPServer, IdCustomHTTPServer, IdContext,
{$ENDIF}
{$ENDIF}
  // sgc
  sgcHTML_Session, sgcHTML_Auth,
{$IFDEF SGC_EDT_PRO}
  // The component CRUD page sends its forms over the WebSocket, and this is
  // what receives them.
  sgcHTMX_Engine_Server, sgcHTMX_Helpers,
{$ENDIF}
  sgcAdmin_Types, sgcAdmin_Config, sgcAdmin_DB, sgcAdmin_Bcrypt,
  sgcAdmin_Pages, sgcAdmin_Passkeys, sgcAdmin_I18n, sgcAdmin_CustomersCRUD;

    FHTMXEngine: TsgcHTMX_Engine_Server;

{ ... truncated, see the full demo at 60.HTML/01.RunTime/02.AdminCRUD/sgcAdmin_Server.pas }
```

