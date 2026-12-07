# TsgcHTMX_Engine_Server

unit: sgcHTMX_Engine_Server
Edition: All-Access

Add `sgcHTMX_Engine_Server` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Template: TsgcHTMLTemplate_HTMX` | [TsgcHTMLTemplate_HTMX](../types/TsgcHTMLTemplate_HTMX.md) | `__property TsgcHTMLTemplate_HTMX * Template;` |
| `Router: TsgcHTMX_Router` | [TsgcHTMX_Router](../types/TsgcHTMX_Router.md) | `__property TsgcHTMX_Router * Router;` |
| `Auth: TsgcHTMLAuth` | [TsgcHTMLAuth](../types/TsgcHTMLAuth.md) | `__property TsgcHTMLAuth * Auth;` |
| `WebPush: TsgcHTMLWebPush` | [TsgcHTMLWebPush](../types/TsgcHTMLWebPush.md) | `__property TsgcHTMLWebPush * WebPush;` |
| `SSE: TsgcHTMXSSE_Options` | [TsgcHTMXSSE_Options](../types/TsgcHTMXSSE_Options.md) | `__property TsgcHTMXSSE_Options * SSE;` |
| `ComponentEvents: TsgcHTMXComponentEvents_Options` | [TsgcHTMXComponentEvents_Options](../types/TsgcHTMXComponentEvents_Options.md) | `__property TsgcHTMXComponentEvents_Options * ComponentEvents;` |
| `Server: TsgcHTMLServer` | `TsgcHTMLServer` | `__property TsgcHTMLServer * Server;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnHTMXMessage: TsgcHTMXMessageEvent` | [TsgcHTMXMessageEvent](../types/TsgcHTMXMessageEvent.md) | `__property TsgcHTMXMessageEvent OnHTMXMessage;` |

## Methods

Delphi

```pascal
function DispatchMessage(const aConnection: TsgcWSConnection; const aText: string): string;
function MessageSession(const aConnection: TsgcWSConnection; aAuth: TsgcHTMLAuth = nil): TsgcHTMLSession;
function DispatchRequest(AContext: TIdContext; ARequestInfo: TIdHTTPRequestInfo; AResponseInfo: TIdHTTPResponseInfo): Boolean;
function DispatchDirect(aRequest: TsgcHTMXDispatchRequest; aResponse: TsgcHTMXDispatchResponse): Boolean;
function CanDispatchRequest(const aDocument: string): Boolean;
function IsComponentFilePath(const aDocument: string): Boolean;
function CanDispatchRequest(const aDocument, aMethod: string): Boolean;
procedure PushFragment(const aGuid: string; const aFragment: TsgcHTMX_Fragment);
procedure PushFragment(const aGuid, aHTML: string);
procedure BroadcastFragment(const aFragment: TsgcHTMX_Fragment; const aChannel: string = ''; const aExclude: string = '');
procedure BroadcastFragment(const aHTML: string; const aChannel: string = ''; const aExclude: string = '');
function GetPageHTML: string;
function GetBoostedPageHTML: string;
procedure RegisterEventComponent(AComponent: TComponent);
procedure UnRegisterEventComponent(AComponent: TComponent);
function GetEventComponentKey(AComponent: TComponent): string;
function GetComponentEventEndpoint: string;
```

C++Builder

```cpp
UnicodeString __fastcall DispatchMessage(TsgcWSConnection * const aConnection, const UnicodeString aText);
TsgcHTMLSession * __fastcall MessageSession(TsgcWSConnection * const aConnection, TsgcHTMLAuth * aAuth = nil);
bool __fastcall DispatchRequest(TIdContext * AContext, TIdHTTPRequestInfo * ARequestInfo, TIdHTTPResponseInfo * AResponseInfo);
bool __fastcall DispatchDirect(TsgcHTMXDispatchRequest * aRequest, TsgcHTMXDispatchResponse * aResponse);
bool __fastcall CanDispatchRequest(const UnicodeString aDocument);
bool __fastcall IsComponentFilePath(const UnicodeString aDocument);
bool __fastcall CanDispatchRequest(const UnicodeString aDocument, const UnicodeString aMethod);
void __fastcall PushFragment(const UnicodeString aGuid, TsgcHTMX_Fragment * const aFragment);
void __fastcall PushFragment(const UnicodeString aGuid, const UnicodeString aHTML);
void __fastcall BroadcastFragment(TsgcHTMX_Fragment * const aFragment, const UnicodeString aChannel = '', const UnicodeString aExclude = '');
void __fastcall BroadcastFragment(const UnicodeString aHTML, const UnicodeString aChannel = '', const UnicodeString aExclude = '');
UnicodeString __fastcall GetPageHTML();
UnicodeString __fastcall GetBoostedPageHTML();
void __fastcall RegisterEventComponent(TComponent * AComponent);
void __fastcall UnRegisterEventComponent(TComponent * AComponent);
UnicodeString __fastcall GetEventComponentKey(TComponent * AComponent);
UnicodeString __fastcall GetComponentEventEndpoint();
```

