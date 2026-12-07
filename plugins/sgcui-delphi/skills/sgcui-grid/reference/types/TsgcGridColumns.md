# TsgcGridColumns

kind: class
unit: sgcGrid_Columns

## Properties

| Delphi | Type |
| --- | --- |
| `VisibleColumn[Index: Integer]: TsgcGridColumn (read-only)` | [TsgcGridColumn](./TsgcGridColumn.md) |
| `Items[Index: Integer]: TsgcGridColumn` | [TsgcGridColumn](./TsgcGridColumn.md) |
| `Version: Cardinal (read-only)` | `Cardinal` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnModelChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function Add: TsgcGridColumn;
function Add(const aFieldName, aCaption: string; aDataType: TsgcGridDataType = gdtText): TsgcGridColumn;
function FindByField(const aFieldName: string): TsgcGridColumn;
function IndexOfField(const aFieldName: string): Integer;
function VisibleCount: Integer;
```

