# TsgcAvaloniaPivotFieldList

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid.Avalonia
host: Avalonia
delphi: TsgcVCLPivotFieldList, TsgcFMXPivotFieldList (unit sgcPivotGrid_FieldList_VCL)

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaPivotFieldList x:Name="AvaloniaPivotFieldList1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcAvaloniaPivotFieldList` |
| `DefaultDateGroupingProperty` | `TsgcPivotDateGrouping` | `TsgcAvaloniaPivotFieldList` |
| `DeferUpdateProperty` | `bool` | `TsgcAvaloniaPivotFieldList` |
| `FontSizeProperty` | `double` | `TsgcAvaloniaPivotFieldList` |
| `LayoutProperty` | `TsgcPivotFieldListLayout` | `TsgcAvaloniaPivotFieldList` |
| `PivotGridProperty` | `object` | `TsgcAvaloniaPivotFieldList` |
| `ShowFilterAreaProperty` | `bool` | `TsgcAvaloniaPivotFieldList` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaPivotFieldList` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | A $AARRGGBB accent. 0 (default) uses the accent of the theme. |
| `TsgcPivotDateGrouping DefaultDateGrouping { get; set; }` | [TsgcPivotDateGrouping](../types/TsgcPivotDateGrouping.md) | The grouping given to a date column dropped from the column list on Filters, Columns or Rows, not on Values. Default pvdNone. |
| `bool DeferUpdate { get; set; }` | `bool` | Collects the changes of the user and applies them only on ApplyChanges, with one recalculation. Default False. |
| `TsgcPivotEngine Engine { get; set; }` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | Public. An engine set in code takes priority over the engine of PivotGrid, for a headless engine. |
| `double FontSize { get; set; }` | `double` | The font size in points. |
| `uint FrameCount { get; }` | `uint` | |
| `TsgcPivotFieldListLayout Layout { get; set; }` | [TsgcPivotFieldListLayout](../types/TsgcPivotFieldListLayout.md) | pvlPanel (the default): the field list above the four zones. pvlBar: the field buttons of a pivot chart, the zones in one bar. Registered edition. |
| `int MaxFPS { get; set; }` | `int` | The highest number of frames per second the control draws. |
| `TsgcPivotBeforeFieldMoveEvent OnBeforeFieldMove { get; set; }` | [TsgcPivotBeforeFieldMoveEvent](../types/TsgcPivotBeforeFieldMoveEvent.md) | Before the user moves a field: aFieldName, aFrom, aTo and var aAllow. For a source column dropped into a zone aFrom equals aTo. Removing a field raises no move event. |
| `TsgcPivotFieldMovedEvent OnFieldMoved { get; set; }` | [TsgcPivotFieldMovedEvent](../types/TsgcPivotFieldMovedEvent.md) | After a field was added or moved: aField. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `object PivotGrid { get; set; }` | `object` | The pivot grid whose engine the list edits, a TsgcVCLPivotGrid or a TsgcFMXPivotGrid. |
| `ContextMenu PrefilterMenu { get; }` | `ContextMenu` | Public. The menu, with one item that calls EditPrefilter. Read only. |
| `bool ShowFilterArea { get; set; }` | `bool` | Shows the Filters zone. Default True. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault (default, follows the application theme), utLight, utDark or utCustom. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ApplyChanges()` | `void` | Assigns the pending layout to the engine when DeferUpdate is True. |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `void ContentChanged()` | `void` | |
| `bool EditPrefilter()` | `bool` | Opens the modal dialog of the Prefilter of the engine and returns True when the user applied a change. |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `bool HitTest(Point point)` | `bool` | |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `bool ShowPrefilterMenu(double X, double Y)` | `bool` | Opens the popup menu with the item Prefilter... at a local point. A right click on the list calls it, except while a drag is running. |

