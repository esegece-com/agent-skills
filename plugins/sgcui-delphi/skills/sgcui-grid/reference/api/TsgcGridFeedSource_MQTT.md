# TsgcGridFeedSource_MQTT

unit: sgcGridWS_Source_MQTT

Add `sgcGridWS_Source_MQTT` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Client: TsgcWSPClient_MQTT` | `TsgcWSPClient_MQTT` | `__property TsgcWSPClient_MQTT * Client;` |
| `Topic: string` | `string` | `__property UnicodeString Topic;` |
| `GridData: TsgcGridData` | [TsgcGridData](../types/TsgcGridData.md) | `__property TsgcGridData * GridData;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `DeletePath: string` | `string` | `__property UnicodeString DeletePath;` |
| `Fields: TStrings` | `TStrings` | `__property TStrings * Fields;` |
| `Grid: TComponent` | `TComponent` | `__property TComponent * Grid;` |
| `KeyPath: string` | `string` | `__property UnicodeString KeyPath;` |
| `MaxRowsPerMessage: Integer` | `Integer` | `__property int MaxRowsPerMessage;` |
| `RowsPath: string` | `string` | `__property UnicodeString RowsPath;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnError: TsgcGridFeedErrorEvent` | [TsgcGridFeedErrorEvent](../types/TsgcGridFeedErrorEvent.md) | `__property TsgcGridFeedErrorEvent OnError;` |
| `OnRow: TsgcGridFeedRowEvent` | [TsgcGridFeedRowEvent](../types/TsgcGridFeedRowEvent.md) | `__property TsgcGridFeedRowEvent OnRow;` |

## Methods

Delphi

```pascal
function ProcessPublish(const aTopic, aText: string): Integer;
function ResolveGridData: TsgcGridData;
```

C++Builder

```cpp
int __fastcall ProcessPublish(const UnicodeString aTopic, const UnicodeString aText);
TsgcGridData * __fastcall ResolveGridData();
```

