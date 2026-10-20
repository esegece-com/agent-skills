# TsgcUIAIChatProvider

unit: sgcUICoreWS_AI

Add `sgcUICoreWS_AI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Chat: TsgcAI_Chat` | `TsgcAI_Chat` | `__property TsgcAI_Chat * Chat;` |
| `Timeout: Integer` | `Integer` | `__property int Timeout;` |

## Methods

Delphi

```pascal
function Execute(aRequest: TsgcUIAIRequest): string;
```

C++Builder

```cpp
UnicodeString __fastcall Execute(TsgcUIAIRequest * aRequest);
```

