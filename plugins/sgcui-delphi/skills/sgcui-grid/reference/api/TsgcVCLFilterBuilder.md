# TsgcVCLFilterBuilder

unit: sgcGrid_FilterBuilder_VCL

Add `sgcGrid_FilterBuilder_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Class:** TsgcVCLFilterBuilder (unit sgcGrid_FilterBuilder_VCL, Windows only). FireMonkey: TsgcFMXFilterBuilder. In .NET: TsgcWinFormsFilterBuilder, see .NET Filter Builder.

The VCL control of the filter builder. It shows a **TsgcUIFilter** tree (see Filter Conditions) through a TsgcGridFilterBuilderView, edits it in place with the sgcEditors controls and applies it to a grid. It is on the SGC Grid page of the component palette and in every edition, Community included.

### Dialog

- **sgcVCLFilterBuilderExecute**(aGrid: TComponent; const aCaption: string = ''): Boolean shows the builder in a themed, sizeable form with Clear, OK and Cancel. It loads the filter of the grid, and OK applies it. While Apply fails the error shows in the form and the form stays open. Esc cancels, Ctrl+Enter is OK.
- The overload (aFilter: TsgcUIFilter; aFields: TsgcUIFilterFields; const aCaption: string = '') edits a tree of your own, validated on OK, with no grid.

### Example

```pascal
uses
  SysUtils, Classes, Variants, Controls, Forms, Dialogs,
  sgcUICore_Filter, sgcUICore_Filter_SQL, sgcGrid_FilterBuilder_VCL,
  sgcGrid_VCL;

procedure ShowWhere(aBuilder: TsgcVCLFilterBuilder);
var
  oParams: TsgcUIFilterSQLParams;
  i: Integer;
  vText: string;
begin
  oParams := TsgcUIFilterSQLParams.Create;
  try
    vText := 'WHERE ' + aBuilder.SQLWhere(ufdSQLServer, oParams);
    for i := 0 to oParams.Count - 1 do
      vText := vText + sLineBreak + oParams.Names[i] + ' = ' +
        VarToStr(oParams.Values[i]);
    ShowMessage(vText);
  finally
    oParams.Free;
  end;
end;
```

```cpp
#include <vcl.h>
#include "sgcUICore_Filter_SQL.hpp"
#include "sgcGrid_FilterBuilder_VCL.hpp"

void ShowWhere(TsgcVCLFilterBuilder *aBuilder)
{
  TsgcUIFilterSQLParams *oParams = new TsgcUIFilterSQLParams();
  try
  {
    String vText = "WHERE " + aBuilder->SQLWhere(ufdSQLServer, oParams);
    for (int i = 0; i < oParams->Count(); i++)
      vText = vText + sLineBreak + oParams->Names[i] + " = " +
        VarToStr(oParams->Values[i]);
    ShowMessage(vText);
  }
  __finally
  {
    delete oParams;
  }
}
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
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | Default utDefault. The sgcUI theme of the control and of its editors. |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` | The name screen readers read for the tree, else "Filter builder". |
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
procedure SetBounds(aLeft, aTop, aWidth, aHeight: Integer);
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
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall SetBounds(int aLeft, int aTop, int aWidth, int aHeight);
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
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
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

