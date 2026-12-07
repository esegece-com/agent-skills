# TsgcVCLPivotFieldList

unit: sgcPivotGrid_FieldList_VCL

Add `sgcPivotGrid_FieldList_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPivotGrid_FieldList_VCL

**TsgcVCLPivotFieldList** is the VCL field list. Bound to a pivot grid, it lets the user build the layout by drag and drop. It inherits from TsgcUIVCLControl and publishes the usual VCL layout properties. Its member checklist is a TsgcVCLPivotMemberPopup and its aggregation menu a TPopupMenu.

### How the user works with it

- The source columns are listed on top, with a check mark for the columns that are in the layout. Below are four zones: Filters, Columns, Rows and Values.
- Drag a column into a zone to add a field. Drag a chip to another zone to move it, or out of the zones to remove it.
- A column dropped on Values gets Count when it is a text column and Sum otherwise. The button of a Values chip opens a menu with every aggregation except Custom.
- The filter button of a Filters, Columns or Rows chip opens the member checklist, with a search box and Select All. OK writes FilterValues and FilterExclude, see Filters.
- A date chip, a field whose source column is a date, in Filters, Columns or Rows shows a menu button next to its filter button. It opens the Group by submenu: None, Year, Quarter, Month, Week and Day, with a check on the current DateGrouping. The choice follows DeferUpdate, like the aggregation menu of a Values chip. See Date grouping.
- A number chip, a field whose source column is an integer or a float, in Filters, Columns or Rows shows the same menu button. It opens Group... and Ungroup. Group... opens the editor with Starting at, Ending at and By, with an Auto box for each bound and By 10 by default, and OK applies the numeric ranges. Ungroup clears them. See Numeric ranges and manual groups.
- The field menu of a Columns or Rows chip starts with four sort commands: Sort A to Z, Sort Z to A, Sort Largest to Smallest, Sort Smallest to Largest. The active sort shows a check mark, and the choice follows DeferUpdate. See Sorting.
- The member checklist has a context menu on a right click: Group selected... groups the checked members under a name (Group1, Group2 and so on by default), Rename group... renames the group of the focused row, and Ungroup dissolves it. The checklist opens again after each command.
- A new field of a date column dropped from the column list on Filters, Columns or Rows gets DefaultDateGrouping. When the column is already shown outside Values and all its fields there are grouped, a drop on Columns or Rows adds it again, one grouping finer than the finest of them: Year, then Quarter, Month, Week and Day. Dragging the column again builds a hierarchy such as Year > Quarter. When Day is already shown, the drop moves the field as before.
- The column list, the chips and the drag text show the column captions, see Column captions.
- Label filters and value filters are set in code or in the Object Inspector.
- A right click on the list opens a menu with the item Prefilter..., which opens the editor of the prefilter of the engine. See Prefilter.

In code, **Model.IsDateField(aField)** returns True for a field of a date source column, not a calculated field, and **Model.SetFieldDateGrouping(aField, aGrouping)** sets the grouping of a field and follows DeferUpdate. **Model.IsNumberField(aField)** returns True for an integer or float source column, **Model.SetFieldNumericGrouping(aField, aInterval, aStart, aEnd, aAutoStart, aAutoEnd)** sets the ranges (an interval of 0 ungroups), and **Model.GroupMembers**, **Model.RenameGroup** and **Model.UngroupMember** edit the manual groups.

### Bar layout

With **Layout** = pvlBar the control is the field buttons of a pivot chart: no field list, and the zones left to right in one bar, Filters (with ShowFilterArea), Columns, Rows and Values. The buttons wrap onto new lines, and the control sets its Height from the content unless its parent sizes it. A button dropped outside the zones removes its field. The second button of a Columns or Rows button opens the field menu: Expand entire field, Collapse entire field and Remove field. For a date field the field menu also has Group by, and a date button in Filters, Columns or Rows has the Group by menu button of the panel layout. Left and Right move the focus along the bar, with Ctrl they reorder. Fields are added in a panel field list, dragging from a panel into the bar is not supported.

In code, **Model.ExpandField(aField, aExpand)** expands or collapses every member of a row or column field (view state, it ignores DeferUpdate and returns False for the innermost field of its area), and **Model.RemoveField(aField)** removes a field and follows DeferUpdate. The bar layout is an advanced feature, not part of the Community edition.

### Example

```pascal
uses
  SysUtils, Controls, Forms,
  sgcPivotGrid_Types, sgcPivotGrid_VCL, sgcPivotGrid_FieldList_VCL;

type
  TFieldListRules = class
  public
    procedure BeforeFieldMove(Sender: TObject; const aFieldName: string;
      aFrom, aTo: TsgcPivotArea; var aAllow: Boolean);
  end;

procedure TFieldListRules.BeforeFieldMove(Sender: TObject;
  const aFieldName: string; aFrom, aTo: TsgcPivotArea; var aAllow: Boolean);
begin
  // the customer names never go to the columns
  if SameText(aFieldName, 'Customer') and (aTo = pvaColumn) then
    aAllow := False;
end;

function AddFieldList(aForm: TForm; aGrid: TsgcVCLPivotGrid;
  aRules: TFieldListRules): TsgcVCLPivotFieldList;
begin
  Result := TsgcVCLPivotFieldList.Create(aForm);
  Result.Parent := aForm;
  Result.Align := alRight;
  Result.Width := 260;
  Result.PivotGrid := aGrid;
  // collect the changes, the grid recalculates on ApplyChanges
  Result.DeferUpdate := True;
  Result.OnBeforeFieldMove := aRules.BeforeFieldMove;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Engine: TsgcPivotEngine` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | `__property TsgcPivotEngine * Engine;` | Public. An engine set in code takes priority over the engine of PivotGrid, for a headless engine. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `PivotGrid: TComponent` | `TComponent` | `__property TComponent * PivotGrid;` | The pivot grid whose engine the list edits, a TsgcVCLPivotGrid or a TsgcFMXPivotGrid. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default, follows the application theme), utLight, utDark or utCustom. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` | A $AARRGGBB accent. 0 (default) uses the accent of the theme. |
| `FontSize: Double` | `Double` | `__property double FontSize;` | The font size in points. |
| `ShowFilterArea: Boolean` | `Boolean` | `__property bool ShowFilterArea;` | Shows the Filters zone. Default True. |
| `DeferUpdate: Boolean` | `Boolean` | `__property bool DeferUpdate;` | Collects the changes of the user and applies them only on ApplyChanges, with one recalculation. Default False. |
| `DefaultDateGrouping: TsgcPivotDateGrouping` | [TsgcPivotDateGrouping](../types/TsgcPivotDateGrouping.md) | `__property TsgcPivotDateGrouping DefaultDateGrouping;` | The grouping given to a date column dropped from the column list on Filters, Columns or Rows, not on Values. Default pvdNone. |
| `Layout: TsgcPivotFieldListLayout` | [TsgcPivotFieldListLayout](../types/TsgcPivotFieldListLayout.md) | `__property TsgcPivotFieldListLayout Layout;` | pvlPanel (the default): the field list above the four zones. pvlBar: the field buttons of a pivot chart, the zones in one bar. Registered edition. |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` | The highest number of frames per second the control draws. |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnBeforeFieldMove: TsgcPivotBeforeFieldMoveEvent` | [TsgcPivotBeforeFieldMoveEvent](../types/TsgcPivotBeforeFieldMoveEvent.md) | `__property TsgcPivotBeforeFieldMoveEvent OnBeforeFieldMove;` | Before the user moves a field: aFieldName, aFrom, aTo and var aAllow. For a source column dropped into a zone aFrom equals aTo. Removing a field raises no move event. |
| `OnFieldMoved: TsgcPivotFieldMovedEvent` | [TsgcPivotFieldMovedEvent](../types/TsgcPivotFieldMovedEvent.md) | `__property TsgcPivotFieldMovedEvent OnFieldMoved;` | After a field was added or moved: aField. |

## Methods

Delphi

```pascal
procedure ApplyChanges;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall ApplyChanges();
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

| Methods | Description |
| --- | --- |
| `ApplyChanges` | Assigns the pending layout to the engine when DeferUpdate is True. |

## Method details

### ApplyChanges

Assigns the pending layout to the engine when DeferUpdate is True.

```pascal
procedure ApplyChanges;
```

```cpp
void __fastcall ApplyChanges();
```

