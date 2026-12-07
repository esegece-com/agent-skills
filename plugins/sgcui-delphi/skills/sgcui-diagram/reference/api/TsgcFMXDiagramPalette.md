# TsgcFMXDiagramPalette

unit: sgcDiagram_FMX

Add `sgcDiagram_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcFMXDiagramPalette (unit sgcDiagram_FMX) is the FireMonkey palette for a TsgcFMXDiagramView. It has the properties, items and events of TsgcVCLDiagramPalette: View, Items, IconSize, ShowCaptions, Theme, MaxFPS, Model, DragPayload, OnItemClick and LoadDefaultItems.

### Differences from the VCL palette

- On the desktop platforms a drag starts the FMX drag and drop of the form; the view shows the preview while the pointer is over it.
- On iOS and Android there is no drag service: a tap on an item arms the shape tool of the view, and a tap on the view places the shape.

Libraries, ShowSearch, SearchText and Model.VisibleItemCount work as on the VCL palette. SearchBox is the FMX TEdit of the search, nil until ShowSearch is first set to True.

### Notes

- A click on an item sets the Tool of the view to dgtShape and its ShapeTool to the shape of the item; a click or a drag on the view then creates the node, and Esc goes back to dgtSelect. A fragment item is only placed by drag and drop.
- Dragging an item onto the view shows a preview and drops the node, or the fragment, at the pointer as one undo step. The payload never goes through the system clipboard.
- Items.AddShape(aCategory, aCaption, aShape, aWidth, aHeight, aText) and Items.AddFragment(aCategory, aCaption, aFragment) add items in code. LoadDefaultItems restores the default items.

### Example

```pascal
uses
  FMX.Forms, FMX.Types,
  sgcDiagram_Types, sgcDiagram_Palette, sgcDiagram_FMX;

procedure CreateOrgPalette(aForm: TForm; aView: TsgcFMXDiagramView);
var
  oPalette: TsgcFMXDiagramPalette;
begin
  oPalette := TsgcFMXDiagramPalette.Create(aForm);
  oPalette.Parent := aForm;
  oPalette.Align := TAlignLayout.Left;
  oPalette.Width := 160;
  oPalette.IconSize := 40;
  oPalette.View := aView;
  oPalette.Items.Clear;
  oPalette.Items.AddShape('People', 'Manager', dgsRoundRect, 160, 60, 'Manager');
  oPalette.Items.AddShape('People', 'Employee', dgsRectangle, 140, 50, 'Employee');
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
| `CanFocus` |  | `__property CanFocus;` |  |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |  |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Height` |  | `__property Height;` |  |
| `HitTest` |  | `__property HitTest;` |  |
| `Margins` |  | `__property Margins;` |  |
| `Opacity` |  | `__property Opacity;` |  |
| `Padding` |  | `__property Padding;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `Position` |  | `__property Position;` |  |
| `Size` |  | `__property Size;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `View: TsgcFMXDiagramView` | [TsgcFMXDiagramView](../types/TsgcFMXDiagramView.md) | `__property TsgcFMXDiagramView * View;` | The diagram view that receives the clicked or dragged items. |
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
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |

## Methods

Delphi

```pascal
procedure DragEnd;
procedure LoadDefaultItems;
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
void __fastcall DragEnd();
void __fastcall LoadDefaultItems();
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

