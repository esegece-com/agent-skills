# TsgcHTMLComponent_Heatmap

unit: sgcHTML_Component_Heatmap
Edition: All-Access

Add `sgcHTML_Component_Heatmap` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Cells: TsgcHTMLHeatmapCells` | [TsgcHTMLHeatmapCells](../types/TsgcHTMLHeatmapCells.md) | `__property TsgcHTMLHeatmapCells * Cells;` |
| `RowLabels: TStringList` | `TStringList` | `__property TStringList * RowLabels;` |
| `ColumnLabels: TStringList` | `TStringList` | `__property TStringList * ColumnLabels;` |
| `MinColor: string` | `string` | `__property UnicodeString MinColor;` |
| `MaxColor: string` | `string` | `__property UnicodeString MaxColor;` |
| `EmptyColor: string` | `string` | `__property UnicodeString EmptyColor;` |
| `MinValue: Double` | `Double` | `__property double MinValue;` |
| `MaxValue: Double` | `Double` | `__property double MaxValue;` |
| `AutoMin: Boolean` | `Boolean` | `__property bool AutoMin;` |
| `AutoMax: Boolean` | `Boolean` | `__property bool AutoMax;` |
| `CellSize: Integer` | `Integer` | `__property int CellSize;` |
| `CellGap: Integer` | `Integer` | `__property int CellGap;` |
| `ShowValues: Boolean` | `Boolean` | `__property bool ShowValues;` |
| `ShowLegend: Boolean` | `Boolean` | `__property bool ShowLegend;` |
| `ShowRowLabels: Boolean` | `Boolean` | `__property bool ShowRowLabels;` |
| `ShowColumnLabels: Boolean` | `Boolean` | `__property bool ShowColumnLabels;` |
| `Rounded: Boolean` | `Boolean` | `__property bool Rounded;` |
| `Decimals: Integer` | `Integer` | `__property int Decimals;` |
| `FontSize: Integer` | `Integer` | `__property int FontSize;` |
| `LabelColor: string` | `string` | `__property UnicodeString LabelColor;` |
| `HTML: string (read-only)` | `string` | `__property UnicodeString HTML /* read-only */;` |
| `ColumnWidthSet: Boolean (read-only)` | `Boolean` | `__property bool ColumnWidthSet /* read-only */;` |
| `PageBuilder: TsgcHTMLPageBuilder` | [TsgcHTMLPageBuilder](../types/TsgcHTMLPageBuilder.md) | `__property TsgcHTMLPageBuilder * PageBuilder;` |
| `Section: string` | `string` | `__property UnicodeString Section;` |
| `SectionTitle: string` | `string` | `__property UnicodeString SectionTitle;` |
| `SectionOrder: Integer` | `Integer` | `__property int SectionOrder;` |
| `ColumnWidth: TsgcHTMLColWidth` | [TsgcHTMLColWidth](../types/TsgcHTMLColWidth.md) | `__property TsgcHTMLColWidth ColumnWidth;` |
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
| `AriaLabel: string` | `string` | `__property UnicodeString AriaLabel;` |
| `AriaRole: string` | `string` | `__property UnicodeString AriaRole;` |
| `AriaDescribedBy: string` | `string` | `__property UnicodeString AriaDescribedBy;` |
| `Left` |  | `__property Left;` |
| `Top` |  | `__property Top;` |
| `Width` |  | `__property Width;` |
| `Height` |  | `__property Height;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |

## Methods

Delphi

```pascal
procedure SetCell(aRow, aCol: Integer; aValue: Double);
function FindCell(aRow, aCol: Integer): TsgcHTMLHeatmapCell;
procedure ClearData;
procedure LoadFromDataSet(aDataSet: TDataSet; const aRowField, aColField, aValueField: string);
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
void __fastcall SetCell(int aRow, int aCol, double aValue);
TsgcHTMLHeatmapCell * __fastcall FindCell(int aRow, int aCol);
void __fastcall ClearData();
void __fastcall LoadFromDataSet(TDataSet * aDataSet, const UnicodeString aRowField, const UnicodeString aColField, const UnicodeString aValueField);
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

