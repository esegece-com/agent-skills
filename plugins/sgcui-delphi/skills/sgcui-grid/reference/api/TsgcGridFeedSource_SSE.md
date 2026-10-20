# TsgcGridFeedSource_SSE

unit: sgcGridWS_Source_SSE

Add `sgcGridWS_Source_SSE` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Client: TsgcHTTP1Client` | `TsgcHTTP1Client` | `__property TsgcHTTP1Client * Client;` |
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
function ProcessChunk(const aText: string): Integer;
procedure ResetStream;
function ResolveGridData: TsgcGridData;
```

C++Builder

```cpp
int __fastcall ProcessChunk(const UnicodeString aText);
void __fastcall ResetStream();
TsgcGridData * __fastcall ResolveGridData();
```

