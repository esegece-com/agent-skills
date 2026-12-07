# TsgcFMXFilterBuilder

unit: sgcGrid_FilterBuilder_FMX

Add `sgcGrid_FilterBuilder_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Class:** TsgcFMXFilterBuilder (unit sgcGrid_FilterBuilder_FMX, from Delphi XE6). VCL: TsgcVCLFilterBuilder.

The FireMonkey control of the filter builder, for Windows, macOS, Linux, Android and iOS. It has the same properties, methods and events as TsgcVCLFilterBuilder: Grid, GridData, Fields, AutoFields, ApplyMode, AutoApply, ReadOnly, FilterJSON, Filter, View, LastError, Theme, Apply, LoadFromGrid, LoadFromAI, Clear, AddCondition, AddGroup, RemoveFocused, AsText, SQLWhere, DataSetFilter, OnChange, OnApply, OnApplyError and OnGetFieldValues. It is on the SGC Grid page of the component palette and in every edition, Community included.

### Differences from the VCL builder

- The published layout members are the FireMonkey ones: Align, Anchors, Position, Size, Width, Height, Margins, Padding, Opacity, CanFocus (default True), HitTest (default True), TabOrder, TabStop, Enabled, Visible, PopupMenu, Hint and ShowHint.
- The in place editors are the FMX twins of the sgcEditors controls: TsgcFMXLookupEdit, TsgcFMXButtonEdit, TsgcFMXSpinEdit, TsgcFMXDatePicker, TsgcFMXDateTimePicker and TsgcFMXTokenEdit. A choice list drops down at once only on a form that is shown.
- Coordinates are the local units of FireMonkey, which are the logical pixels of the view, so the layout follows the scene scale.
- Tab moves part by part while the builder has the focus. At the ends of the rows the form moves the focus.

### Dialogs

| Function | Description |
| --- | --- |
| sgcFMXFilterBuilderExecute(aGrid: TComponent; const aCaption: string = ''): Boolean | Shows the builder in a form with ShowModal and applies the tree on OK. Windows, macOS and Linux. On Android and iOS it raises EsgcUIFilterError. |
| sgcFMXFilterBuilderExecute(aFilter: TsgcUIFilter; aFields: TsgcUIFilterFields; const aCaption: string = ''): Boolean | Edits a tree of your own with the given fields, validated on OK. |
| sgcFMXFilterBuilderShow(aGrid: TComponent; aOnClose: TsgcFMXFilterBuilderCloseEvent; const aCaption: string = '') | Shows the same form and returns at once, on every platform. When the form closes, aOnClose gets the builder of the dialog as Sender and aApplied. The form frees itself. Use it on Android and iOS. |

TsgcFMXFilterBuilderCloseEvent = procedure(Sender: TObject; aApplied: Boolean) of object.

### Example

```pascal
uses
  System.SysUtils, System.Classes, FMX.Forms, FMX.Dialogs,
  sgcGrid_FilterBuilder_FMX, sgcGrid_FMX;

procedure TfrmMain.btnFilterClick(Sender: TObject);
begin
  // returns at once on every platform, Android and iOS included
  sgcFMXFilterBuilderShow(Grid1, FilterClosed, 'Filter orders');
end;

procedure TfrmMain.FilterClosed(Sender: TObject; aApplied: Boolean);
begin
  if aApplied then
    lblFilter.Text := TsgcFMXFilterBuilder(Sender).AsText;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Filter: TsgcUIFilter (read-only)` | [TsgcUIFilter](../types/TsgcUIFilter.md) | `__property TsgcUIFilter * Filter /* read-only */;` | Public, read only. The tree being edited. |
| `View: TsgcGridFilterBuilderView (read-only)` | [TsgcGridFilterBuilderView](../types/TsgcGridFilterBuilderView.md) | `__property TsgcGridFilterBuilderView * View /* read-only */;` | Public, read only. The neutral view that lays out, paints and handles the keys. |
| `GridData: TsgcGridData` | [TsgcGridData](../types/TsgcGridData.md) | `__property TsgcGridData * GridData;` | Public. The data to filter directly. It wins over Grid. |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` | Public, read only. The reason of the last failed Apply. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `CanFocus` |  | `__property CanFocus;` |  |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |  |
| `ClipParent: Boolean` | `Boolean` | `__property bool ClipParent;` |  |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Locked: Boolean` | `Boolean` | `__property bool Locked;` |  |
| `Height` |  | `__property Height;` |  |
| `HitTest` |  | `__property HitTest;` |  |
| `Padding` |  | `__property Padding;` |  |
| `Opacity` |  | `__property Opacity;` |  |
| `Margins` |  | `__property Margins;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `Position` |  | `__property Position;` |  |
| `Size` |  | `__property Size;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | Default utDefault. The sgcUI theme of the control and of its editors. |
| `Fields: TsgcUIFilterFields` | [TsgcUIFilterFields](../types/TsgcUIFilterFields.md) | `__property TsgcUIFilterFields * Fields;` | The fields offered: Name, Caption, DataType, Values and DisplayFormat each. When empty and AutoFields is True, the fields come from the columns of the grid. |
| `Grid: TComponent` | `TComponent` | `__property TComponent * Grid;` | The grid to filter: any component with a TsgcGridData, such as a TsgcVCLGrid. |
| `ApplyMode: TsgcGridFilterApplyMode` | [TsgcGridFilterApplyMode](../types/TsgcGridFilterApplyMode.md) | `__property TsgcGridFilterApplyMode ApplyMode;` | fbaAuto (default), fbaColumnFilters or fbaCondition: how Apply writes the tree, see Filter Builder. |
| `AutoApply: Boolean` | `Boolean` | `__property bool AutoApply;` | Default False. Applies after every change that leaves a valid tree. |
| `AutoFields: Boolean` | `Boolean` | `__property bool AutoFields;` | Default True. Takes the fields from the columns while Fields is empty. |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` | Default False. Shows the tree without editing. |
| `FilterJSON: string` | `string` | `__property UnicodeString FilterJSON;` | The tree as canonical JSON. It is streamed with the form and loaded in Loaded. |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` | The name screen readers read for the tree, else "Filter builder". |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` | The tree changed. |
| `OnApply: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnApply;` | Apply wrote the tree to the grid. |
| `OnApplyError: TsgcGridFilterApplyErrorEvent` | [TsgcGridFilterApplyErrorEvent](../types/TsgcGridFilterApplyErrorEvent.md) | `__property TsgcGridFilterApplyErrorEvent OnApplyError;` | Apply failed; aError is the reason. |
| `OnGetFieldValues: TsgcGridFilterGetValuesEvent` | [TsgcGridFilterGetValuesEvent](../types/TsgcGridFilterGetValuesEvent.md) | `__property TsgcGridFilterGetValuesEvent OnGetFieldValues;` | Fills the suggestions of an In or NotIn list for a field without Values. Left empty, the distinct values of the grid column are used. |

## Methods

Delphi

```pascal
function CommitEdit: Boolean;
procedure CancelEdit;
function Apply: Boolean;
procedure LoadFromGrid;
procedure LoadFromAI(aAI: TsgcGridAI);
procedure Clear;
function AddCondition: TsgcUIFilterCondition;
function AddGroup: TsgcUIFilterGroup;
function RemoveFocused: Boolean;
function AsText: string;
function SQLWhere(aDialect: TsgcUIFilterSQLDialect; aParams: TsgcUIFilterSQLParams): string;
function DataSetFilter: string;
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
bool __fastcall CommitEdit();
void __fastcall CancelEdit();
bool __fastcall Apply();
void __fastcall LoadFromGrid();
void __fastcall LoadFromAI(TsgcGridAI * aAI);
void __fastcall Clear();
TsgcUIFilterCondition * __fastcall AddCondition();
TsgcUIFilterGroup * __fastcall AddGroup();
bool __fastcall RemoveFocused();
UnicodeString __fastcall AsText();
UnicodeString __fastcall SQLWhere(TsgcUIFilterSQLDialect aDialect, TsgcUIFilterSQLParams * aParams);
UnicodeString __fastcall DataSetFilter();
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

| Methods | Description |
| --- | --- |
| `Apply` | Validates the tree and writes it to the grid in ApplyMode. False with LastError and OnApplyError, else OnApply. |
| `LoadFromGrid` | Reads the column filters and the filter condition of the grid into the tree. |
| `LoadFromAI` | Fills the tree with the filters of the last question of the AI (LastOps) as a root AND. Call aAI.Reset before Apply, so the AI filter does not stay on top. |
| `Clear` | Empties the tree. |
| `AddCondition` | Add a condition or a group at the focused node, like Insert and Ctrl+Insert. |
| `AddGroup` | Add a condition or a group at the focused node, like Insert and Ctrl+Insert. |
| `RemoveFocused` | Removes the focused node (never the root). |
| `AsText` | The readable, localized text form of the tree. |
| `SQLWhere` | The tree as an SQL WHERE clause without the WHERE word, '' when empty or invalid. aParams (TsgcUIFilterSQLParams) gets the parameter values; nil writes literals. |
| `DataSetFilter` | The tree as a TDataSet.Filter expression. |

## Method details

### Apply

Validates the tree and writes it to the grid in ApplyMode. False with LastError and OnApplyError, else OnApply.

```pascal
function Apply: Boolean;
```

```cpp
bool __fastcall Apply();
```

### LoadFromGrid

Reads the column filters and the filter condition of the grid into the tree.

```pascal
procedure LoadFromGrid;
```

```cpp
void __fastcall LoadFromGrid();
```

### LoadFromAI

Fills the tree with the filters of the last question of the AI (LastOps) as a root AND. Call aAI.Reset before Apply, so the AI filter does not stay on top.

```pascal
procedure LoadFromAI(aAI: TsgcGridAI);
```

```cpp
void __fastcall LoadFromAI(TsgcGridAI * aAI);
```

### Clear

Empties the tree.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### AddCondition

Add a condition or a group at the focused node, like Insert and Ctrl+Insert.

```pascal
function AddCondition: TsgcUIFilterCondition;
```

```cpp
TsgcUIFilterCondition * __fastcall AddCondition();
```

### AddGroup

Add a condition or a group at the focused node, like Insert and Ctrl+Insert.

```pascal
function AddGroup: TsgcUIFilterGroup;
```

```cpp
TsgcUIFilterGroup * __fastcall AddGroup();
```

### RemoveFocused

Removes the focused node (never the root).

```pascal
function RemoveFocused: Boolean;
```

```cpp
bool __fastcall RemoveFocused();
```

### AsText

The readable, localized text form of the tree.

```pascal
function AsText: string;
```

```cpp
UnicodeString __fastcall AsText();
```

### SQLWhere

The tree as an SQL WHERE clause without the WHERE word, '' when empty or invalid. aParams (TsgcUIFilterSQLParams) gets the parameter values; nil writes literals.

```pascal
function SQLWhere(aDialect: TsgcUIFilterSQLDialect; aParams: TsgcUIFilterSQLParams): string;
```

```cpp
UnicodeString __fastcall SQLWhere(TsgcUIFilterSQLDialect aDialect, TsgcUIFilterSQLParams * aParams);
```

### DataSetFilter

The tree as a TDataSet.Filter expression.

```pascal
function DataSetFilter: string;
```

```cpp
UnicodeString __fastcall DataSetFilter();
```

