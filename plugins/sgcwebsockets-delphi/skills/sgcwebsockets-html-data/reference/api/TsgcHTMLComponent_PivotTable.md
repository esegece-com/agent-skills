# TsgcHTMLComponent_PivotTable

unit: sgcHTML_Component_PivotTable
Edition: All-Access

Add `sgcHTML_Component_PivotTable` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `DataFields: TStringList` | `TStringList` | `__property TStringList * DataFields;` |
| `Data: TStringList` | `TStringList` | `__property TStringList * Data;` |
| `QueryState: TsgcHTMLAIQueryState (read-only)` | [TsgcHTMLAIQueryState](../types/TsgcHTMLAIQueryState.md) | `__property TsgcHTMLAIQueryState * QueryState /* read-only */;` |
| `RowFields: TsgcHTMLPivotFields` | [TsgcHTMLPivotFields](../types/TsgcHTMLPivotFields.md) | `__property TsgcHTMLPivotFields * RowFields;` |
| `ColumnFields: TsgcHTMLPivotFields` | [TsgcHTMLPivotFields](../types/TsgcHTMLPivotFields.md) | `__property TsgcHTMLPivotFields * ColumnFields;` |
| `Measures: TsgcHTMLPivotMeasures` | [TsgcHTMLPivotMeasures](../types/TsgcHTMLPivotMeasures.md) | `__property TsgcHTMLPivotMeasures * Measures;` |
| `Striped: Boolean` | `Boolean` | `__property bool Striped;` |
| `Bordered: Boolean` | `Boolean` | `__property bool Bordered;` |
| `Hover: Boolean` | `Boolean` | `__property bool Hover;` |
| `Compact: Boolean` | `Boolean` | `__property bool Compact;` |
| `EmptyCellText: string` | `string` | `__property UnicodeString EmptyCellText;` |
| `Caption: string` | `string` | `__property UnicodeString Caption;` |
| `TableID: string` | `string` | `__property UnicodeString TableID;` |
| `TotalText: string` | `string` | `__property UnicodeString TotalText;` |
| `ShowRowTotals: Boolean` | `Boolean` | `__property bool ShowRowTotals;` |
| `ShowColumnTotals: Boolean` | `Boolean` | `__property bool ShowColumnTotals;` |
| `ShowGrandTotal: Boolean` | `Boolean` | `__property bool ShowGrandTotal;` |
| `AIQueryEnabled: Boolean` | `Boolean` | `__property bool AIQueryEnabled;` |
| `AIQueryPlaceholder: string` | `string` | `__property UnicodeString AIQueryPlaceholder;` |
| `AIQueryButtonText: string` | `string` | `__property UnicodeString AIQueryButtonText;` |
| `AIAssistant: TsgcHTMLAIAssistant` | [TsgcHTMLAIAssistant](../types/TsgcHTMLAIAssistant.md) | `__property TsgcHTMLAIAssistant * AIAssistant;` |
| `AIPersistState: Boolean` | `Boolean` | `__property bool AIPersistState;` |
| `Expandable: Boolean` | `Boolean` | `__property bool Expandable;` |
| `ExpandAll: Boolean` | `Boolean` | `__property bool ExpandAll;` |
| `FilterFields: TsgcHTMLPivotFields` | [TsgcHTMLPivotFields](../types/TsgcHTMLPivotFields.md) | `__property TsgcHTMLPivotFields * FilterFields;` |
| `Heatmap: Boolean` | `Boolean` | `__property bool Heatmap;` |
| `HeatmapMinColor: string` | `string` | `__property UnicodeString HeatmapMinColor;` |
| `HeatmapMaxColor: string` | `string` | `__property UnicodeString HeatmapMaxColor;` |
| `HeatmapMeasure: Integer` | `Integer` | `__property int HeatmapMeasure;` |
| `DrillThroughURL: string` | `string` | `__property UnicodeString DrillThroughURL;` |
| `DrillThroughTarget: string` | `string` | `__property UnicodeString DrillThroughTarget;` |
| `ShowExport: Boolean` | `Boolean` | `__property bool ShowExport;` |
| `ExportFileName: string` | `string` | `__property UnicodeString ExportFileName;` |
| `ExportCSVText: string` | `string` | `__property UnicodeString ExportCSVText;` |
| `ExportXLSXText: string` | `string` | `__property UnicodeString ExportXLSXText;` |
| `ExportURL: string` | `string` | `__property UnicodeString ExportURL;` |
| `ShowFieldChooser: Boolean` | `Boolean` | `__property bool ShowFieldChooser;` |
| `FieldChooserURL: string` | `string` | `__property UnicodeString FieldChooserURL;` |
| `LinkedChart: TsgcHTMLComponent_Chart` | [TsgcHTMLComponent_Chart](../types/TsgcHTMLComponent_Chart.md) | `__property TsgcHTMLComponent_Chart * LinkedChart;` |
| `LinkedChartMeasure: Integer` | `Integer` | `__property int LinkedChartMeasure;` |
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
procedure Clear;
procedure AddRow(const aValues: array of string);
procedure LoadFromDataSet(aDataSet: TDataSet);
function GetAIColumns: TsgcHTMLAIColumns;
procedure ProcessAIQuery(const aQuery: string);
procedure ClearAIQuery;
procedure LoadAIQueryState(const aJSON: string);
procedure GetDrillThroughRows(const aRowPath, aColPath: TStrings; aResult: TStrings);
procedure SaveToXLSXStream(aStream: TStream);
procedure ApplyLayout(const aRows, aCols, aValues: string);
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
void __fastcall Clear();
void __fastcall AddRow(const UnicodeString *aValues, const NativeInt aValues_High);
void __fastcall LoadFromDataSet(TDataSet * aDataSet);
TsgcHTMLAIColumns * __fastcall GetAIColumns();
void __fastcall ProcessAIQuery(const UnicodeString aQuery);
void __fastcall ClearAIQuery();
void __fastcall LoadAIQueryState(const UnicodeString aJSON);
void __fastcall GetDrillThroughRows(TStrings * const aRowPath, TStrings * const aColPath, TStrings * aResult);
void __fastcall SaveToXLSXStream(TStream * aStream);
void __fastcall ApplyLayout(const UnicodeString aRows, const UnicodeString aCols, const UnicodeString aValues);
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

