# TsgcGaugeFeedSource_SSE

unit: sgcGaugesWS_Source_SSE

Add `sgcGaugesWS_Source_SSE` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Client: TsgcHTTP1Client` | `TsgcHTTP1Client` | `__property TsgcHTTP1Client * Client;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Bindings: TsgcGaugeFeedBindings` | [TsgcGaugeFeedBindings](../types/TsgcGaugeFeedBindings.md) | `__property TsgcGaugeFeedBindings * Bindings;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnError: TsgcGaugeFeedErrorEvent` | [TsgcGaugeFeedErrorEvent](../types/TsgcGaugeFeedErrorEvent.md) | `__property TsgcGaugeFeedErrorEvent OnError;` |
| `OnValue: TsgcGaugeFeedValueEvent` | [TsgcGaugeFeedValueEvent](../types/TsgcGaugeFeedValueEvent.md) | `__property TsgcGaugeFeedValueEvent OnValue;` |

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

