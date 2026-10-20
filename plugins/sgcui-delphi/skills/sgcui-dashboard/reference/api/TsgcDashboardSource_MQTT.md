# TsgcDashboardSource_MQTT

unit: sgcDashboardWS_Source_MQTT

Add `sgcDashboardWS_Source_MQTT` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Client: TsgcWSPClient_MQTT` | `TsgcWSPClient_MQTT` | `__property TsgcWSPClient_MQTT * Client;` |
| `Topic: string` | `string` | `__property UnicodeString Topic;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Card: TComponent` | `TComponent` | `__property TComponent * Card;` |
| `TitlePath: string` | `string` | `__property UnicodeString TitlePath;` |
| `TrendValuePath: string` | `string` | `__property UnicodeString TrendValuePath;` |
| `ValueFormat: string` | `string` | `__property UnicodeString ValueFormat;` |
| `ValuePath: string` | `string` | `__property UnicodeString ValuePath;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnValue: TsgcDashboardSourceValueEvent` | [TsgcDashboardSourceValueEvent](../types/TsgcDashboardSourceValueEvent.md) | `__property TsgcDashboardSourceValueEvent OnValue;` |

## Methods

Delphi

```pascal
function ProcessPublish(const aTopic, aText: string): Boolean;
```

C++Builder

```cpp
bool __fastcall ProcessPublish(const UnicodeString aTopic, const UnicodeString aText);
```

