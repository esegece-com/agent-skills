# TsgcHTMLComponent_TreeMap

unit: sgcHTML_Component_TreeMap
Edition: All-Access

Add `sgcHTML_Component_TreeMap` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Items: TsgcHTMLTreeMapItems` | [TsgcHTMLTreeMapItems](../types/TsgcHTMLTreeMapItems.md) | `__property TsgcHTMLTreeMapItems * Items;` |
| `Width: Integer` | `Integer` | `__property int Width;` |
| `Height: Integer` | `Integer` | `__property int Height;` |
| `ShowLabels: Boolean` | `Boolean` | `__property bool ShowLabels;` |
| `ShowValues: Boolean` | `Boolean` | `__property bool ShowValues;` |
| `Padding: Integer` | `Integer` | `__property int Padding;` |
| `ColorScheme: TsgcHTMLTreeMapScheme` | [TsgcHTMLTreeMapScheme](../types/TsgcHTMLTreeMapScheme.md) | `__property TsgcHTMLTreeMapScheme * ColorScheme;` |
| `MinLabelSize: Integer` | `Integer` | `__property int MinLabelSize;` |
| `FontSize: Integer` | `Integer` | `__property int FontSize;` |
| `Decimals: Integer` | `Integer` | `__property int Decimals;` |
| `BackgroundColor: string` | `string` | `__property UnicodeString BackgroundColor;` |
| `HTML: string (read-only)` | `string` | `__property UnicodeString HTML /* read-only */;` |
| `PageBuilder: TsgcHTMLPageBuilder` | [TsgcHTMLPageBuilder](../types/TsgcHTMLPageBuilder.md) | `__property TsgcHTMLPageBuilder * PageBuilder;` |
| `Section: string` | `string` | `__property UnicodeString Section;` |
| `SectionTitle: string` | `string` | `__property UnicodeString SectionTitle;` |
| `SectionOrder: Integer` | `Integer` | `__property int SectionOrder;` |
| `ColumnWidth: TsgcHTMLColWidth` | [TsgcHTMLColWidth](../types/TsgcHTMLColWidth.md) | `__property TsgcHTMLColWidth * ColumnWidth;` |
| `RowGroup: Integer` | `Integer` | `__property int RowGroup;` |
| `ComponentVisible: Boolean` | `Boolean` | `__property bool ComponentVisible;` |
| `DataSource: TDataSource` | `TDataSource` | `__property TDataSource * DataSource;` |
| `DataAutoRefresh: Boolean` | `Boolean` | `__property bool DataAutoRefresh;` |
| `HTMXEngine: TComponent` | `TComponent` | `__property TComponent * HTMXEngine;` |
| `ElementID: string` | `string` | `__property UnicodeString ElementID;` |
| `CSSClass: string` | `string` | `__property UnicodeString CSSClass;` |
| `Style: string` | `string` | `__property UnicodeString Style;` |
| `Attributes: string` | `string` | `__property UnicodeString Attributes;` |
| `Slot: string` | `string` | `__property UnicodeString Slot;` |
| `Left` |  | `__property Left;` |
| `Top` |  | `__property Top;` |
| `Align` |  | `__property Align;` |
| `Anchors` |  | `__property Anchors;` |
| `Constraints` |  | `__property Constraints;` |
| `Hint` |  | `__property Hint;` |
| `ShowHint` |  | `__property ShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: string` | `string` | `__property UnicodeString OnClick;` |
| `OnDblClick` |  | `__property OnDblClick;` |

## Methods

Delphi

```pascal
function AddItem(const aLabel: string; aValue: Double; const aColor: string = ''): TsgcHTMLTreeMapItem;
procedure ClearData;
procedure LoadFromDataSet(aDataSet: TDataSet; const aLabelField, aValueField: string);
```

C++Builder

```cpp
TsgcHTMLTreeMapItem * __fastcall AddItem(const UnicodeString aLabel, double aValue, const UnicodeString aColor = '');
void __fastcall ClearData();
void __fastcall LoadFromDataSet(TDataSet * aDataSet, const UnicodeString aLabelField, const UnicodeString aValueField);
```

