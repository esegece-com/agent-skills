# TsgcHTMLEngine_Server

unit: sgcHTML_Engine_Server
Edition: All-Access

Add `sgcHTML_Engine_Server` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Server: TsgcHTMLServer` | `TsgcHTMLServer` | `__property TsgcHTMLServer * Server;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Methods

Delphi

```pascal
procedure RegisterEventComponent(aComponent: TComponent);
procedure UnRegisterEventComponent(aComponent: TComponent);
function GetEventComponentKey(aComponent: TComponent): string;
function GetComponentEventEndpoint: string;
```

C++Builder

```cpp
void __fastcall RegisterEventComponent(TComponent * aComponent);
void __fastcall UnRegisterEventComponent(TComponent * aComponent);
UnicodeString __fastcall GetEventComponentKey(TComponent * aComponent);
UnicodeString __fastcall GetComponentEventEndpoint();
```

