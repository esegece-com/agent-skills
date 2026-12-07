# TsgcPropertyGridInspector

kind: class
unit: sgcEditors_PropertyGrid

## Properties

| Delphi | Type |
| --- | --- |
| `View: TsgcPropertyGridView` | [TsgcPropertyGridView](./TsgcPropertyGridView.md) |
| `FilterText: string` | `string` |
| `ReadOnly: Boolean` | `Boolean` |
| `MaxDepth: Integer` | `Integer` |
| `Categories: TStrings` | `TStrings` |
| `Descriptions: TStrings` | `TStrings` |
| `FormatSettings: TFormatSettings` | `TFormatSettings` |
| `LastError: string (read-only)` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnPropertyChanging: TsgcPropertyGridChangingEvent` | [TsgcPropertyGridChangingEvent](./TsgcPropertyGridChangingEvent.md) |
| `OnPropertyChanged: TsgcPropertyGridChangedEvent` | [TsgcPropertyGridChangedEvent](./TsgcPropertyGridChangedEvent.md) |
| `OnGetCategory: TsgcPropertyGridCategoryEvent` | [TsgcPropertyGridCategoryEvent](./TsgcPropertyGridCategoryEvent.md) |
| `OnGetDescription: TsgcPropertyGridDescriptionEvent` | [TsgcPropertyGridDescriptionEvent](./TsgcPropertyGridDescriptionEvent.md) |
| `OnFilterProperty: TsgcPropertyGridFilterEvent` | [TsgcPropertyGridFilterEvent](./TsgcPropertyGridFilterEvent.md) |
| `OnGetCustomRows: TsgcPropertyGridCustomRowsEvent` | [TsgcPropertyGridCustomRowsEvent](./TsgcPropertyGridCustomRowsEvent.md) |

## Methods

```pascal
procedure SetObjects(const aObjects: array of TPersistent);
procedure ClearObjects;
function ObjectCount: Integer;
function GetObject(aIndex: Integer): TPersistent;
procedure Rebuild;
procedure Refresh;
function RootCount: Integer;
function Root(aIndex: Integer): TsgcPropertyGridRow;
function VisibleCount: Integer;
function VisibleRow(aIndex: Integer): TsgcPropertyGridRow;
function IndexOfVisible(aRow: TsgcPropertyGridRow): Integer;
function FindRow(const aPath: string): TsgcPropertyGridRow;
function GetValue(const aPath: string): string;
function SetValue(const aPath, aValue: string): Boolean;
function SetRowValue(aRow: TsgcPropertyGridRow; const aValue: string): Boolean;
function GetDescription(aRow: TsgcPropertyGridRow): string;
procedure Expand(aRow: TsgcPropertyGridRow);
procedure Collapse(aRow: TsgcPropertyGridRow);
procedure ExpandAll;
procedure CollapseAll;
class function DefaultCategory(const aPropName: string): string;
class function CategoryCaption(const aCategory: string): string;
```

