# TsgcGridFeedSource_WebSocket

unit: sgcGridWS_Source_WebSocket

Add `sgcGridWS_Source_WebSocket` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Client: TsgcWebSocketClient` | `TsgcWebSocketClient` | `__property TsgcWebSocketClient * Client;` |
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
function ProcessMessage(const aText: string): Integer;
function ResolveGridData: TsgcGridData;
```

C++Builder

```cpp
int __fastcall ProcessMessage(const UnicodeString aText);
TsgcGridData * __fastcall ResolveGridData();
```

