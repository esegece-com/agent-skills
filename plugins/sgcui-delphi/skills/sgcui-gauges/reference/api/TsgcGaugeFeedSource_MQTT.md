# TsgcGaugeFeedSource_MQTT

unit: sgcGaugesWS_Source_MQTT

Add `sgcGaugesWS_Source_MQTT` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Client: TsgcWSPClient_MQTT` | `TsgcWSPClient_MQTT` | `__property TsgcWSPClient_MQTT * Client;` |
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
function ProcessPublish(const aTopic, aText: string): Integer;
```

C++Builder

```cpp
int __fastcall ProcessPublish(const UnicodeString aTopic, const UnicodeString aText);
```

