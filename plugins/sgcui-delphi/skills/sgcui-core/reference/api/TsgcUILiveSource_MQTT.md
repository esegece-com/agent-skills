# TsgcUILiveSource_MQTT

unit: sgcUICoreWS_Live_MQTT

Add `sgcUICoreWS_Live_MQTT` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Client: TsgcWSPClient_MQTT` | `TsgcWSPClient_MQTT` | `__property TsgcWSPClient_MQTT * Client;` |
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
function ProcessPublish(const aTopic, aText: string): Integer;
```

C++Builder

```cpp
int __fastcall ProcessPublish(const UnicodeString aTopic, const UnicodeString aText);
```

