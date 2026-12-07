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

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Filter: TsgcUIFilter (read-only)` | [TsgcUIFilter](../types/TsgcUIFilter.md) | `__property TsgcUIFilter * Filter /* read-only */;` |
| `View: TsgcGridFilterBuilderView (read-only)` | [TsgcGridFilterBuilderView](../types/TsgcGridFilterBuilderView.md) | `__property TsgcGridFilterBuilderView * View /* read-only */;` |
| `GridData: TsgcGridData` | [TsgcGridData](../types/TsgcGridData.md) | `__property TsgcGridData * GridData;` |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `CanFocus` |  | `__property CanFocus;` |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |
| `ClipParent: Boolean` | `Boolean` | `__property bool ClipParent;` |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Locked: Boolean` | `Boolean` | `__property bool Locked;` |
| `Height` |  | `__property Height;` |
| `HitTest` |  | `__property HitTest;` |
| `Padding` |  | `__property Padding;` |
| `Opacity` |  | `__property Opacity;` |
| `Margins` |  | `__property Margins;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `Fields: TsgcUIFilterFields` | [TsgcUIFilterFields](../types/TsgcUIFilterFields.md) | `__property TsgcUIFilterFields * Fields;` |
| `Grid: TComponent` | `TComponent` | `__property TComponent * Grid;` |
| `ApplyMode: TsgcGridFilterApplyMode` | [TsgcGridFilterApplyMode](../types/TsgcGridFilterApplyMode.md) | `__property TsgcGridFilterApplyMode ApplyMode;` |
| `AutoApply: Boolean` | `Boolean` | `__property bool AutoApply;` |
| `AutoFields: Boolean` | `Boolean` | `__property bool AutoFields;` |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` |
| `FilterJSON: string` | `string` | `__property UnicodeString FilterJSON;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` |
| `OnApply: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnApply;` |
| `OnApplyError: TsgcGridFilterApplyErrorEvent` | [TsgcGridFilterApplyErrorEvent](../types/TsgcGridFilterApplyErrorEvent.md) | `__property TsgcGridFilterApplyErrorEvent OnApplyError;` |
| `OnGetFieldValues: TsgcGridFilterGetValuesEvent` | [TsgcGridFilterGetValuesEvent](../types/TsgcGridFilterGetValuesEvent.md) | `__property TsgcGridFilterGetValuesEvent OnGetFieldValues;` |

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

