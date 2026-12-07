# TsgcVCLDiagramPalette

unit: sgcDiagram_VCL

Add `sgcDiagram_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcVCLDiagramPalette (unit sgcDiagram_VCL) shows the shapes the user can add to a TsgcVCLDiagramView, by click or by drag and drop.

### Items

| TsgcDiagramPaletteItem | Meaning |
| --- | --- |
| Category, Caption | The group header and the text under the icon. |
| Shape, Width, Height, Text, Style, PathData | The node the item creates (PathData for dgsPath, in a 0..100 box). |
| Fragment | A JSON fragment, as returned by Diagram.CopySelection. An item with a fragment drops the whole fragment. |
| Payload | Read only. The JSON dropped by the item. |

### Notes

- A click on an item sets the Tool of the view to dgtShape and its ShapeTool to the shape of the item; a click or a drag on the view then creates the node, and Esc goes back to dgtSelect. A fragment item is only placed by drag and drop.
- Dragging an item onto the view shows a preview and drops the node, or the fragment, at the pointer as one undo step. The payload never goes through the system clipboard.
- Items.AddShape(aCategory, aCaption, aShape, aWidth, aHeight, aText) and Items.AddFragment(aCategory, aCaption, aFragment) add items in code. LoadDefaultItems restores the default items.

### Example

```pascal
uses
  Controls, Forms,
  sgcUICore_Theme, sgcDiagram_Types, sgcDiagram_Palette, sgcDiagram_VCL;

procedure CreateFlowPalette(aForm: TForm; aView: TsgcVCLDiagramView);
var
  oPalette: TsgcVCLDiagramPalette;
  oItem: TsgcDiagramPaletteItem;
begin
  oPalette := TsgcVCLDiagramPalette.Create(aForm);
  oPalette.Parent := aForm;
  oPalette.Align := alLeft;
  oPalette.Width := 200;
  oPalette.View := aView;
  oPalette.Items.Clear;
  oPalette.Items.AddShape('Flow', 'Step', dgsProcess, 120, 60, 'Step');
  oPalette.Items.AddShape('Flow', 'Choice', dgsDecision, 140, 80, '?');
  oItem := oPalette.Items.AddShape('Notes', 'Note', dgsText, 160, 40, 'Note');
  oItem.Style.Fill := sgcUIARGB($FF, $FF, $F5, $9D);
  // the current selection of the view as a reusable block
  if aView.Diagram.Selection.Count > 0 then
    oPalette.Items.AddFragment('Blocks', 'My block',
      aView.Diagram.CopySelection);
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Model: TsgcDiagramPaletteModel (read-only)` | [TsgcDiagramPaletteModel](../types/TsgcDiagramPaletteModel.md) | `__property TsgcDiagramPaletteModel * Model /* read-only */;` | Public. The palette model behind the control: layout, hit test and drag payload. Model.VisibleItemCount is the number of items that match the current SearchText, all the items when it is empty. |
| `SearchText: string` | `string` | `__property UnicodeString SearchText;` | Public. The text of the search: only the items whose caption or keywords contain it are listed (case insensitive). It also works without ShowSearch, and the search box shows it. |
| `SearchBox: TEdit (read-only)` | `TEdit` | `__property TEdit * SearchBox /* read-only */;` | Public, read only. The TEdit of the search, nil until ShowSearch is first set to True. |
| `DragPayload: string (read-only)` | `string` | `__property UnicodeString DragPayload /* read-only */;` | Public. The payload of the drag in progress: the JSON of the dragged item. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `DragCursor: TCursor` | `TCursor` | `__property TCursor DragCursor;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `View: TsgcVCLDiagramView` | [TsgcVCLDiagramView](../types/TsgcVCLDiagramView.md) | `__property TsgcVCLDiagramView * View;` | The diagram view that receives the clicked or dragged items. |
| `Items: TsgcDiagramPaletteItems` | [TsgcDiagramPaletteItems](../types/TsgcDiagramPaletteItems.md) | `__property TsgcDiagramPaletteItems * Items;` | The items, a collection of TsgcDiagramPaletteItem shown in a grid, grouped by Category. |
| `Libraries: TStrings` | `TStrings` | `__property TStrings * Libraries;` | The stencil libraries shown instead of Items, one name per line (flowchart, bpmn). Empty shows the default items. See Shape Libraries. |
| `ShowSearch: Boolean` | `Boolean` | `__property bool ShowSearch;` | A search box above the items that filters by caption and keywords (False by default). Setting it to False clears the search. |
| `IconSize: Integer` | `Integer` | `__property int IconSize;` | The size of an item icon in pixels, 32 by default. |
| `ShowCaptions: Boolean` | `Boolean` | `__property bool ShowCaptions;` | Draws the caption under each icon (True by default). |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default, follows the application theme), utLight, utDark or utCustom. |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` | The highest repaint rate of the control. |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnItemClick: TsgcDiagramPaletteItemEvent` | [TsgcDiagramPaletteItemEvent](../types/TsgcDiagramPaletteItemEvent.md) | `__property TsgcDiagramPaletteItemEvent OnItemClick;` | An item is clicked. |

## Methods

Delphi

```pascal
procedure LoadDefaultItems;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall LoadDefaultItems();
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

