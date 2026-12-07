# TsgcUILiveSource_SSE

unit: sgcUICoreWS_Live_SSE

Add `sgcUICoreWS_Live_SSE` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Client: TsgcHTTP1Client` | `TsgcHTTP1Client` | `__property TsgcHTTP1Client * Client;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Bindings: TsgcUILiveBindings` | [TsgcUILiveBindings](../types/TsgcUILiveBindings.md) | `__property TsgcUILiveBindings * Bindings;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnError: TsgcUILiveErrorEvent` | [TsgcUILiveErrorEvent](../types/TsgcUILiveErrorEvent.md) | `__property TsgcUILiveErrorEvent OnError;` |
| `OnMessage: TsgcUILiveMessageEvent` | [TsgcUILiveMessageEvent](../types/TsgcUILiveMessageEvent.md) | `__property TsgcUILiveMessageEvent OnMessage;` |

## Methods

Delphi

```pascal
function ProcessChunk(const aText: string): Integer;
procedure ResetStream;
```

C++Builder

```cpp
int __fastcall ProcessChunk(const UnicodeString aText);
void __fastcall ResetStream();
```

