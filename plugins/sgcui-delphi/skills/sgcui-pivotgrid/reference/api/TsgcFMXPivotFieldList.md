# TsgcFMXPivotFieldList

unit: sgcPivotGrid_FieldList_FMX

Add `sgcPivotGrid_FieldList_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPivotGrid_FieldList_FMX

**TsgcFMXPivotFieldList** is the FireMonkey field list, from Delphi XE6 on (SGC_PIVOTGRID_FMX), with the same zones, drag and drop and filter rules as TsgcVCLPivotFieldList. Its popups open when the button is released over the same chip.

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

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `PrefilterMenu: TPopupMenu (read-only)` | `TPopupMenu` | `__property TPopupMenu * PrefilterMenu /* read-only */;` | Public. The menu, with one item that calls EditPrefilter. Read only. |
| `FocusedMember: string (read-only)` | `string` | `__property UnicodeString FocusedMember /* read-only */;` |  |
| `Engine: TsgcPivotEngine` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | `__property TsgcPivotEngine * Engine;` | Public. An engine set in code takes priority over the engine of PivotGrid, for a headless engine. |
| `Model: TsgcPivotFieldListModel (read-only)` | [TsgcPivotFieldListModel](../types/TsgcPivotFieldListModel.md) | `__property TsgcPivotFieldListModel * Model /* read-only */;` | Public, read only. The framework neutral model with the zones, the chips and the drag state. |
| `AggregationMenu: TPopupMenu (read-only)` | `TPopupMenu` | `__property TPopupMenu * AggregationMenu /* read-only */;` | Public, read only. The aggregation menu and the parts of the member checklist, created the first time they are shown. |
| `GroupingMenu: TPopupMenu (read-only)` | `TPopupMenu` | `__property TPopupMenu * GroupingMenu /* read-only */;` |  |
| `FieldMenu: TPopupMenu (read-only)` | `TPopupMenu` | `__property TPopupMenu * FieldMenu /* read-only */;` |  |
| `FilterPopup: TPopup (read-only)` | `TPopup` | `__property TPopup * FilterPopup /* read-only */;` | Public, read only. The aggregation menu and the parts of the member checklist, created the first time they are shown. |
| `FilterSearch: TEdit (read-only)` | `TEdit` | `__property TEdit * FilterSearch /* read-only */;` | Public, read only. The aggregation menu and the parts of the member checklist, created the first time they are shown. |
| `FilterSelectAll: TCheckBox (read-only)` | `TCheckBox` | `__property TCheckBox * FilterSelectAll /* read-only */;` | Public, read only. The aggregation menu and the parts of the member checklist, created the first time they are shown. |
| `FilterList: TListBox (read-only)` | `TListBox` | `__property TListBox * FilterList /* read-only */;` | Public, read only. The aggregation menu and the parts of the member checklist, created the first time they are shown. |
| `FilterGroupMenu: TPopupMenu (read-only)` | `TPopupMenu` | `__property TPopupMenu * FilterGroupMenu /* read-only */;` |  |
| `GroupPopup: TsgcFMXPivotGroupPopup (read-only)` | [TsgcFMXPivotGroupPopup](../types/TsgcFMXPivotGroupPopup.md) | `__property TsgcFMXPivotGroupPopup * GroupPopup /* read-only */;` |  |
| `PivotGrid: TComponent` | `TComponent` | `__property TComponent * PivotGrid;` | The pivot grid whose engine the list edits, a TsgcVCLPivotGrid or a TsgcFMXPivotGrid. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default, follows the application theme), utLight, utDark or utCustom. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` | A $AARRGGBB accent. 0 (default) uses the accent of the theme. |
| `FontSize: Double` | `Double` | `__property double FontSize;` | The font size in points. |
| `ShowFilterArea: Boolean` | `Boolean` | `__property bool ShowFilterArea;` | Shows the Filters zone. Default True. |
| `DeferUpdate: Boolean` | `Boolean` | `__property bool DeferUpdate;` | Collects the changes of the user and applies them only on ApplyChanges, with one recalculation. Default False. |
| `DefaultDateGrouping: TsgcPivotDateGrouping` | [TsgcPivotDateGrouping](../types/TsgcPivotDateGrouping.md) | `__property TsgcPivotDateGrouping DefaultDateGrouping;` | The grouping given to a date column dropped from the column list on Filters, Columns or Rows, not on Values. Default pvdNone. |
| `Layout: TsgcPivotFieldListLayout` | [TsgcPivotFieldListLayout](../types/TsgcPivotFieldListLayout.md) | `__property TsgcPivotFieldListLayout Layout;` | pvlPanel (the default): the field list above the four zones. pvlBar: the field buttons of a pivot chart, the zones in one bar. Registered edition. |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` | The highest number of frames per second the control draws. |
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
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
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
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` | `__property TMouseWheelEvent OnMouseWheel;` |  |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |  |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |  |
| `OnPainting` |  | `__property OnPainting;` |  |
| `OnPaint` |  | `__property OnPaint;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |
| `OnResized` |  | `__property OnResized;` |  |

## Methods

Delphi

```pascal
function HitAt(X, Y: Single): TsgcPivotFieldListHitInfo;
procedure ApplyChanges;
procedure ShowAggregationMenu(aField: TsgcPivotField);
function EditPrefilter: Boolean;
function ShowPrefilterMenu(X, Y: Single): Boolean;
procedure ShowGroupingMenu(aField: TsgcPivotField);
procedure ShowMemberFilter(aField: TsgcPivotField);
procedure CloseMemberFilter(aApply: Boolean);
function ShowRangeEditor(aField: TsgcPivotField): Boolean;
procedure GroupChecked;
procedure RenameFocusedGroup;
procedure UngroupFocused;
function IsFilterGroup(const aMember: string): Boolean;
function FilterCheckedCount: Integer;
procedure ShowFieldMenu(aField: TsgcPivotField);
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
TsgcPivotFieldListHitInfo __fastcall HitAt(float X, float Y);
void __fastcall ApplyChanges();
void __fastcall ShowAggregationMenu(TsgcPivotField * aField);
bool __fastcall EditPrefilter();
bool __fastcall ShowPrefilterMenu(float X, float Y);
void __fastcall ShowGroupingMenu(TsgcPivotField * aField);
void __fastcall ShowMemberFilter(TsgcPivotField * aField);
void __fastcall CloseMemberFilter(bool aApply);
bool __fastcall ShowRangeEditor(TsgcPivotField * aField);
void __fastcall GroupChecked();
void __fastcall RenameFocusedGroup();
void __fastcall UngroupFocused();
bool __fastcall IsFilterGroup(const UnicodeString aMember);
int __fastcall FilterCheckedCount();
void __fastcall ShowFieldMenu(TsgcPivotField * aField);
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
| `HitAt` | The part of the list under a local point. |
| `ApplyChanges` | Assigns the pending layout to the engine when DeferUpdate is True, with one recalculation. |
| `ShowAggregationMenu` | Opens the aggregation menu of a Values field. |
| `EditPrefilter` | Opens the dialog of the Prefilter of the engine and returns True when the user applied a change. On Android and iOS the dialog does not block and the function returns False. |
| `ShowPrefilterMenu` | Opens the popup menu with the item Prefilter... at a local point. A right click on the list calls it, except while a drag is running. |
| `ShowMemberFilter` | Opens the member checklist of a Filters, Columns or Rows field. |
| `CloseMemberFilter` | Closes the member checklist. aApply writes the checked members to the filter. |

## Method details

### HitAt

The part of the list under a local point.

```pascal
function HitAt(X, Y: Single): TsgcPivotFieldListHitInfo;
```

```cpp
TsgcPivotFieldListHitInfo __fastcall HitAt(float X, float Y);
```

**Returns:** TsgcPivotFieldListHitInfo

### ApplyChanges

Assigns the pending layout to the engine when DeferUpdate is True, with one recalculation.

```pascal
procedure ApplyChanges;
```

```cpp
void __fastcall ApplyChanges();
```

### ShowAggregationMenu

Opens the aggregation menu of a Values field.

```pascal
procedure ShowAggregationMenu(aField: TsgcPivotField);
```

```cpp
void __fastcall ShowAggregationMenu(TsgcPivotField * aField);
```

### EditPrefilter

Opens the dialog of the Prefilter of the engine and returns True when the user applied a change. On Android and iOS the dialog does not block and the function returns False.

```pascal
function EditPrefilter: Boolean;
```

```cpp
bool __fastcall EditPrefilter();
```

**Returns:** Boolean

### ShowPrefilterMenu

Opens the popup menu with the item Prefilter... at a local point. A right click on the list calls it, except while a drag is running.

```pascal
function ShowPrefilterMenu(X, Y: Single): Boolean;
```

```cpp
bool __fastcall ShowPrefilterMenu(float X, float Y);
```

**Returns:** Boolean

### ShowMemberFilter

Opens the member checklist of a Filters, Columns or Rows field.

```pascal
procedure ShowMemberFilter(aField: TsgcPivotField);
```

```cpp
void __fastcall ShowMemberFilter(TsgcPivotField * aField);
```

### CloseMemberFilter

Closes the member checklist. aApply writes the checked members to the filter.

```pascal
procedure CloseMemberFilter(aApply: Boolean);
```

```cpp
void __fastcall CloseMemberFilter(bool aApply);
```

