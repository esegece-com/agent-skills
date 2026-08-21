# TsgcHTMLComponent_Sparkline

unit: sgcHTML_Component_Sparkline
Edition: All-Access

Add `sgcHTML_Component_Sparkline` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `ValueCount: Integer (read-only)` | `Integer` | `__property int ValueCount /* read-only */;` |
| `ValueItem[aIndex[aIndex: Integer]: Double (read-only)` | `Double` | `__property double ValueItem[aIndex[aIndex: Integer] /* read-only */;` |
| `Values: TStringList` | `TStringList` | `__property TStringList * Values;` |
| `ChartType: TsgcHTMLSparklineType` | [TsgcHTMLSparklineType](../types/TsgcHTMLSparklineType.md) | `__property TsgcHTMLSparklineType * ChartType;` |
| `Width: Integer` | `Integer` | `__property int Width;` |
| `Height: Integer` | `Integer` | `__property int Height;` |
| `LineColor: string` | `string` | `__property UnicodeString LineColor;` |
| `FillColor: string` | `string` | `__property UnicodeString FillColor;` |
| `LineWidth: Integer` | `Integer` | `__property int LineWidth;` |
| `ShowLastPoint: Boolean` | `Boolean` | `__property bool ShowLastPoint;` |
| `ShowMinMax: Boolean` | `Boolean` | `__property bool ShowMinMax;` |
| `Min: Double` | `Double` | `__property double Min;` |
| `Max: Double` | `Double` | `__property double Max;` |
| `AutoMin: Boolean` | `Boolean` | `__property bool AutoMin;` |
| `AutoMax: Boolean` | `Boolean` | `__property bool AutoMax;` |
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
procedure AddValue(aValue: Double);
procedure SetData(const aValues: array of Double);
procedure ClearData;
procedure LoadFromDataSet(aDataSet: TDataSet; const aValueField: string);
```

C++Builder

```cpp
void __fastcall AddValue(double aValue);
void __fastcall SetData(const array of Double aValues);
void __fastcall ClearData();
void __fastcall LoadFromDataSet(TDataSet * aDataSet, const UnicodeString aValueField);
```

