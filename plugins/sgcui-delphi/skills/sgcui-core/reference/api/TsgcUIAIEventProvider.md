# TsgcUIAIEventProvider

unit: sgcUICore_AI

Add `sgcUICore_AI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Timeout: Integer` | `Integer` | `__property int Timeout;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnRequest: TsgcUIAIRequestEvent` | [TsgcUIAIRequestEvent](../types/TsgcUIAIRequestEvent.md) | `__property TsgcUIAIRequestEvent OnRequest;` |

## Methods

Delphi

```pascal
function Execute(aRequest: TsgcUIAIRequest): string;
```

C++Builder

```cpp
UnicodeString __fastcall Execute(TsgcUIAIRequest * aRequest);
```

