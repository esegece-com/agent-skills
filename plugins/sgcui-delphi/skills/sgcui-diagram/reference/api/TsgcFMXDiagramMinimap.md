# TsgcFMXDiagramMinimap

unit: sgcDiagram_FMX

Add `sgcDiagram_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcFMXDiagramMinimap (unit sgcDiagram_FMX) shows an overview of the whole diagram of a TsgcFMXDiagramView, with the visible part of the view as a rectangle. A click or a drag pans the view, the mouse wheel and the plus and minus keys zoom it, and the arrow keys pan it. The minimap is part of every edition.

### Example

```pascal
uses
  FMX.Types, sgcDiagram_FMX;

procedure TfrmMain.FormCreate(Sender: TObject);
var
  oMinimap: TsgcFMXDiagramMinimap;
begin
  oMinimap := TsgcFMXDiagramMinimap.Create(Self);
  oMinimap.Parent := layRight;
  oMinimap.Align := TAlignLayout.Bottom;
  oMinimap.Height := 160;
  oMinimap.View := sgcDiagramView1;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Model: TsgcDiagramMinimapModel (read-only)` | [TsgcDiagramMinimapModel](../types/TsgcDiagramMinimapModel.md) | `__property TsgcDiagramMinimapModel * Model /* read-only */;` | Public. The TsgcDiagramMinimapModel behind the control: the cached image of the diagram, the transforms between the minimap and the world, and the pointer and key handling. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `CanFocus` |  | `__property CanFocus;` | True by default, so the keyboard reaches the minimap. |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Height` |  | `__property Height;` |  |
| `HitTest` |  | `__property HitTest;` |  |
| `Margins` |  | `__property Margins;` |  |
| `Opacity` |  | `__property Opacity;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `Position` |  | `__property Position;` |  |
| `Size` |  | `__property Size;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` | True by default, so the keyboard reaches the minimap. |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `View: TsgcFMXDiagramView` | [TsgcFMXDiagramView](../types/TsgcFMXDiagramView.md) | `__property TsgcFMXDiagramView * View;` | The diagram view it shows and controls. One view can have several minimaps. |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` | The highest repaint rate of the control. |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |

## Methods

Delphi

```pascal
function AccessibleText: string;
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
UnicodeString __fastcall AccessibleText();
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
| `AccessibleText` | The viewport as screen readers read it, for example 'Viewport 20% to 60% horizontally, 0% to 45% vertically'. |

## Method details

### AccessibleText

The viewport as screen readers read it, for example 'Viewport 20% to 60% horizontally, 0% to 45% vertically'.

```pascal
function AccessibleText: string;
```

```cpp
UnicodeString __fastcall AccessibleText();
```

